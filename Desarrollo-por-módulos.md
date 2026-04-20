# Desarrollo por módulos

---

## Visión general

El firmware del sistema se divide en cinco módulos funcionales. La arquitectura usa **una tarea FreeRTOS** (`sensorTask`) para la adquisición de sensores en el Core 0, mientras que el `loop()` corre en el Core 1 y se encarga de la lógica de fusión, alertas físicas, display OLED y atención de solicitudes HTTP.

```
┌──────────────────────────┐         ┌────────────────────────────────────────────┐
│      sensorTask          │         │               loop()                       │
│      Core 0 — P2         │         │               Core 1                       │
│      cada 2 s            │         │  evaluarCalidadAire() · activarAlertas()   │
│                          │         │  actualizarDisplay()  · server.handleClient│
│  leerPMS5003()           │         │  cada 2 s (delay(2000))                    │
│  leerSensorMeteorologico │         └────────────────────────────────────────────┘
│  leerMQ135()             │
└──────────────────────────┘
          │                                       │
          └───────────────────────────────────────┘
             Variables globales protegidas por datosMutex
                    Histórico en RAM — array circular (30 lecturas)
```

> **Decisión de arquitectura:** `sensorTask` corre exclusivamente en el Core 0 con prioridad 2, protegiendo las variables compartidas mediante un mutex (`datosMutex`). El `loop()` corre en el Core 1 y atiende el WebServer, la lógica de fusión, el display y los actuadores. La comunicación entre tareas se hace siempre a través del mutex para evitar condiciones de carrera.

---

## Sensores soportados — Detección automática en `setup()`

El sistema detecta automáticamente el sensor meteorológico disponible en este orden de prioridad:

| Prioridad | Sensor | Variables | Fallback |
|---|---|---|---|
| 1 | BME280 (I2C 0x76 o 0x77) | Temperatura + Humedad + Presión | — |
| 2 | BMP280 (I2C 0x76 o 0x77) | Temperatura + Presión | Humedad fija: 60 % |
| 3 | DHT22 / DHT11 (GPIO 4) | Temperatura + Humedad | Presión fija: 753 hPa (Chía) |

Si ningún sensor responde, el sistema detiene el arranque (`while(1)`) e imprime instrucciones de conexión por Serial.

---

## Módulo 1 — Adquisición de datos (`sensorTask`)

### Descripción

Corre en el **Core 0 con prioridad 2**. Se ejecuta en un bucle infinito con `vTaskDelay(pdMS_TO_TICKS(2000))`, adquiriendo los tres sensores cada 2 segundos. Todas las escrituras a variables compartidas se protegen tomando `datosMutex`.

```cpp
void sensorTask(void* pvParameters) {
  for (;;) {
    leerPMS5003();
    leerSensorMeteorologico();
    leerMQ135();
    vTaskDelay(pdMS_TO_TICKS(2000));
  }
}
```

### Sub-módulo 1A — Sensor PMS5003 (PM2.5)

El PMS5003 envía tramas de 32 bytes por UART2 a 9600 baud. La función verifica alineación de trama por la cabecera `0x42 0x4D` y extrae únicamente **PM2.5 atmosférico** (bytes `[12]` y `[13]`). El rango válido aceptado es 0–1000 µg/m³; valores fuera de rango se descartan. Si no hay datos en el ciclo, la bandera `pms_ok` se pone en `false`.

```cpp
void leerPMS5003() {
  static uint8_t buffer[32];

  while (pmsSerial.available() >= 32) {
    if (pmsSerial.peek() == 0x42) {
      pmsSerial.readBytes(buffer, 32);
      if (buffer[0] == 0x42 && buffer[1] == 0x4D) {
        float valor = (float)(buffer[12] * 256 + buffer[13]);
        if (valor >= 0.0f && valor <= 1000.0f) {
          if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
            pm25_ugm3 = valor;
            pms_ok    = true;
            xSemaphoreGive(datosMutex);
          }
        }
        return;
      }
    } else {
      pmsSerial.read();  // descartar byte para realinear trama
    }
  }

  if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
    pms_ok = false;
    xSemaphoreGive(datosMutex);
  }
}
```

> **Nota:** Esta versión extrae solo PM2.5 atmosférico (bytes 12–13). No se captura PM10.

### Sub-módulo 1B — Sensor meteorológico (BME280 / BMP280 / DHT)

Una sola función unificada atiende los tres sensores según cuál fue detectado en `setup()`. Valida rangos físicos antes de actualizar las variables globales; lecturas inválidas se descartan y el último valor válido persiste.

```cpp
void leerSensorMeteorologico() {
  float t = -999, p = -999, h = -999;

  if (esBME) {
    t = bme.readTemperature();
    p = bme.readPressure() / 100.0f;
    h = bme.readHumidity();
  } else if (esBMP) {
    t = bmp.readTemperature();
    p = bmp.readPressure() / 100.0f;
    h = 60.0f;          // BMP280 no tiene sensor de humedad
  } else if (esDHT) {
    t = dht.readTemperature();
    h = dht.readHumidity();
    p = 753.0f;         // presión fija para Chía (2560 m s.n.m.)
  }

  // Validar rangos físicos antes de actualizar variables globales
  bool tempValida = (!isnan(t) && t > -40 && t < 85);
  bool presValida = (!isnan(p) && p > 300 && p < 1100);
  // ... (humedad también validada)
}
```

### Sub-módulo 1C — Sensor MQ-135 (gas, escala aproximada)

Usa `map()` para convertir el ADC de 12 bits a una escala de 0–500 ppm. **Esta es una escala de demostración, no calibrada con gas real.** No implementa modelo físico logarítmico ni período de precalentamiento en esta versión.

```cpp
void leerMQ135() {
  int   adc = analogRead(MQ135_PIN);
  float ppm = (float)map(adc, 0, 4095, 0, 500);

  if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
    gas_ppm = ppm;
    xSemaphoreGive(datosMutex);
  }
}
```

---

## Módulo 2 — Lógica de fusión (`evaluarCalidadAire`)

### Descripción

Corre en el `loop()` del Core 1 cada 2 segundos. Toma una copia local de las variables protegidas mediante el mutex, evalúa los niveles de PM2.5, gas y condiciones meteorológicas desfavorables, y clasifica la calidad del aire en 4 niveles.

### Umbrales

| Variable | Buena | Moderada | Mala | Muy mala |
|---|---|---|---|---|
| PM2.5 (µg/m³) | ≤ 12 | 12–35 | 35–55 | > 55 |
| Gas (ppm) | ≤ 70 | 70–150 | 150–300 | > 300 |

> Los umbrales de PM2.5 están basados en la OMS 2021 y la Resolución 2254/2017 del MADS Colombia.

### Condiciones meteorológicas desfavorables

Además de PM2.5 y gas, el algoritmo detecta dos condiciones que agravan la calidad del aire:

- **Inversión térmica:** temperatura > 30 °C **y** humedad < 40 % (solo si el sensor es BME280; se ignora con BMP280 o DHT para evitar falsos positivos con valores fijos).
- **Presión baja local:** presión < 730 hPa, ajustado para Chía a 2560 m s.n.m. (solo si el sensor entrega presión real; se ignora con DHT).

### Algoritmo de fusión por combinación de factores

```cpp
void evaluarCalidadAire() {
  // ... toma del mutex y lectura de copia local ...

  bool pm25_critico  = (_pm25 > PM25_MALO);          // > 55 µg/m³
  bool pm25_moderado = (_pm25 > PM25_MODERADO && _pm25 <= PM25_MALO);
  bool pm25_leve     = (_pm25 > PM25_BUENO    && _pm25 <= PM25_MODERADO);

  bool gas_critico   = (_gas > GAS_MALO);             // > 300 ppm
  bool gas_moderado  = (_gas > GAS_MODERADO && _gas <= GAS_MALO);
  bool gas_leve      = (_gas > GAS_BUENO    && _gas <= GAS_MODERADO);

  bool inversion_termica   = (_temp > TEMP_INVERSION && _hum < HUM_INVERSION);
  bool presion_baja_local  = (_pres < PRESION_BAJA);
  bool condicion_desfavorable = inversion_termica || presion_baja_local;

  if (pm25_critico || gas_critico)
    nuevo = MUY_MALA;
  else if ((pm25_moderado && gas_leve)  ||
           (pm25_leve     && gas_moderado) ||
           (pm25_moderado && condicion_desfavorable) ||
           (gas_moderado  && condicion_desfavorable))
    nuevo = MALA;
  else if (pm25_leve || gas_leve || condicion_desfavorable)
    nuevo = MODERADA;
  else
    nuevo = BUENA;
}
```

> **Diferencia con la versión descrita anteriormente:** Este algoritmo no usa conteo de parámetros adversos en igualdad de condiciones. En cambio, usa un modelo de combinación de factores donde las condiciones meteorológicas actúan como **agravantes** de los niveles de PM2.5 y gas, lo cual es más apropiado para la altitud de Chía (2560 m s.n.m.).

---

## Módulo 3 — Alertas físicas (`activarAlertas`)

Corre en el `loop()` del Core 1 cada 2 segundos. Los LEDs y el buzzer reflejan el nivel de calidad. El buzzer puede silenciarse remotamente desde el dashboard mediante el endpoint `POST /alarma/off`, que pone `alarmaActiva = false`.

El patrón de buzzer usa `delay()` (bloqueante dentro del loop), ya que en este diseño el loop no usa FreeRTOS para la gestión de tiempo — la adquisición de sensores está en su propia tarea.

```cpp
void activarAlertas() {
  // Apagar todo al inicio del ciclo
  digitalWrite(LED_VERDE, LOW); digitalWrite(LED_AMARILLO, LOW);
  digitalWrite(LED_ROJO,  LOW); digitalWrite(BUZZER, LOW);

  switch (estadoActual) {
    case BUENA:    digitalWrite(LED_VERDE, HIGH); break;
    case MODERADA: digitalWrite(LED_AMARILLO, HIGH); break;
    case MALA:
      digitalWrite(LED_ROJO, HIGH);
      if (alarmaActiva) {
        digitalWrite(BUZZER, HIGH); delay(100); digitalWrite(BUZZER, LOW);
      }
      break;
    case MUY_MALA:
      digitalWrite(LED_ROJO, HIGH);
      if (alarmaActiva) {
        // Doble beep distinguible del nivel MALA
        digitalWrite(BUZZER, HIGH); delay(200); digitalWrite(BUZZER, LOW); delay(100);
        digitalWrite(BUZZER, HIGH); delay(200); digitalWrite(BUZZER, LOW);
      }
      break;
  }
}
```

---

## Módulo 4 — Display OLED (`actualizarDisplay`)

Corre en el `loop()` del Core 1. Muestra la IP del ESP32 (si hay WiFi), PM2.5, gas, temperatura, humedad, presión y el estado. Si el PMS5003 aún no tiene datos válidos (`pms_ok == false`), muestra `-- (calent.)`. Incluye un indicador gráfico en la esquina inferior: círculo para BUENA, triángulo relleno para cualquier nivel de alerta.

```
┌────────────────┐
│ CALIDAD DEL AIRE│
│ ─────────────── │
│ 192.168.x.x     │
│ PM2.5: 12 ug    │
│ Gas:   87 ppm   │
│ T:18.4 H:72%    │
│ P:748hPa BUENA  │  ← círculo o triángulo
└────────────────┘
```

---

## Módulo 5 — Servidor web embebido (`handleDashboard`, `handleDatos`)

### Modo WiFi — Cliente (STA)

> **Diferencia con el diseño descrito anteriormente:** Esta versión conecta el ESP32 a una **red WiFi existente** (modo Station), no genera su propio Access Point. Las credenciales se configuran directamente en el código.

| Parámetro | Valor |
|---|---|
| SSID | Definido en `WIFI_SSID` (ej. `"Jorge Alarcon"`) |
| URL de acceso | `http://<IP asignada por el router>/` |
| Timeout de conexión | 20 intentos × 500 ms = 10 s máximo |

Si el WiFi no está disponible, el sistema sigue operando en modo local (display + alertas físicas) sin tablero web.

### Sin autenticación HTTP

Esta versión **no implementa login ni cookies de sesión**. El acceso al dashboard está restringido únicamente por pertenecer a la misma WLAN. Cualquier dispositivo en la red puede acceder sin contraseña.

### Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Dashboard HTML completo con tarjetas y tabla histórica |
| GET | `/datos` | JSON con estado actual + histórico completo (array circular) |
| POST | `/alarma/off` | Silencia el buzzer físico remotamente |

### Respuesta JSON de `/datos`

```json
{
  "pm25": 12.10,
  "gas": 87.00,
  "temp": 18.40,
  "hum": 72.00,
  "pres": 748.50,
  "pms_ok": true,
  "estado": "BUENA",
  "alarmaActiva": true,
  "lecturas": 125,
  "historico": [
    { "t": 120, "pm25": 11.80, "gas": 85.00, "temp": 18.20, "hum": 71.50, "pres": 748.30, "estado": "BUENA" }
  ]
}
```

### Dashboard — Características

- Tarjetas individuales para cada variable (PM2.5, gas, temperatura, humedad, presión) con actualización automática cada 3 segundos via `fetch('/datos')`.
- Badge de estado con color semántico (verde / amarillo / rojo / morado).
- Tabla de histórico con las últimas 30 lecturas en orden cronológico, leída del mismo endpoint `/datos`.
- Botón "Silenciar alarma física" que hace `POST /alarma/off`.

### Persistencia del histórico

El histórico se almacena en un **array circular en RAM** de 30 entradas (`HISTORICO_SIZE = 30`). **No usa SPIFFS ni almacenamiento persistente**; los datos se pierden al reiniciar el ESP32.

```cpp
struct Lectura {
  unsigned long timestamp;  // segundos desde arranque
  float pm25, gas, temp, hum, pres;
  CalidadAire estado;
};

Lectura historico[HISTORICO_SIZE];
```

---

## Gestión de errores de hardware

| Fallo | Comportamiento del sistema |
|---|---|
| BME280 no detectado | Intenta BMP280; si falla, intenta DHT22; si falla, detiene el arranque |
| BMP280 activo | Humedad reportada como valor fijo de 60 %; no se evalúa inversión térmica |
| DHT activo | Presión reportada como valor fijo de 753 hPa; no se evalúa presión baja |
| Lectura meteorológica inválida | Se descarta; persiste el último valor válido |
| PMS5003 sin datos en el ciclo | `pms_ok = false`; el display muestra `-- (calent.)`; pm25 = 0 en la fusión |
| WiFi no disponible | Sistema opera en modo local; tablero web inaccesible |
| Mutex no creado | `setup()` detiene el sistema (`while(1)`) |
