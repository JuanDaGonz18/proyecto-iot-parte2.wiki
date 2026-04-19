# Desarrollo por módulos

---

## Visión general

El firmware del sistema se divide en cinco módulos funcionales que se comunican a través de variables globales protegidas. La medición corre en un hilo dedicado de FreeRTOS, mientras que el hilo principal atiende la lógica de decisión, las alertas físicas y las solicitudes HTTP del tablero de control.

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  M1: Adqui- │──►│ M2: Procesa-│──►│ M3: Alertas │   │ M4: Display │   │ M5: Servidor│
│  sición     │   │ miento /    │   │ físicas     │   │ OLED        │   │ web + JSON  │
│  (Task)     │   │ Fusión      │   │ (LEDs+Buzz) │   │             │   │             │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
```

---

## Módulo 1 — Adquisición de datos (FreeRTOS Task)

### Descripción

Este módulo ejecuta la lectura de los tres sensores desde una **tarea FreeRTOS independiente** (`sensorTask`), separada del hilo principal de ejecución. Cumple el requisito técnico del reto que exige que la medición se realice desde una ISR o hilo diferente al hilo principal.

La tarea se bloquea `2 000 ms` con `vTaskDelay()` entre cada ciclo de lectura, liberando el procesador para que el hilo principal pueda atender solicitudes HTTP sin latencia.

### Implementación

```cpp
// Variables globales compartidas (protegidas por mutex)
volatile float temperatura, humedad, presion;
volatile float pm25_ugm3, gas_ppm;
volatile bool  pms_ok = false;

SemaphoreHandle_t datosMutex;

void sensorTask(void *pvParameters) {
  for (;;) {
    leerPMS5003();
    leerBME280();
    leerMQ135();
    vTaskDelay(pdMS_TO_TICKS(2000));
  }
}
```

### Sub-módulo 1.1 — Sensor PMS5003 (PM2.5)

El PMS5003 envía tramas de 32 bytes por UART a 9600 baud. La cabecera de cada trama es `0x42 0x4D`. El byte 12 (high) y byte 13 (low) contienen el valor de PM2.5 en µg/m³ en condiciones atmosféricas estándar.

```cpp
void leerPMS5003() {
  static uint8_t buffer[32];
  while (pmsSerial.available() >= 32) {
    if (pmsSerial.peek() == 0x42) {
      pmsSerial.readBytes(buffer, 32);
      if (buffer[0] == 0x42 && buffer[1] == 0x4D) {
        float valor = buffer[12] * 256 + buffer[13];
        // Validación de rango físico plausible
        if (valor >= 0 && valor <= 1000) {
          if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10))) {
            pm25_ugm3 = valor;
            pms_ok = true;
            xSemaphoreGive(datosMutex);
          }
        }
      }
    } else {
      pmsSerial.read();
    }
  }
}
```

### Sub-módulo 1.2 — Sensores meteorológicos: DHT22 + BMP280 (temperatura, humedad, presión)

> **Decisión de diseño:** El diseño original contemplaba un BME280 para medir temperatura, humedad y presión en un único sensor I2C. Durante el desarrollo se presentaron dos fallas consecutivas de hardware con este componente (ver [Actas de reunión](Actas) y [Autoevaluación](Autoevaluacion)), por lo que se adoptó una solución equivalente con dos sensores disponibles: **DHT22** para temperatura y humedad, y **BMP280** para presión atmosférica. La combinación cubre exactamente las mismas tres variables meteorológicas y no afecta la lógica de fusión ni los requisitos del reto.

#### DHT22 — Temperatura y humedad relativa

El DHT22 utiliza un protocolo de comunicación propietario de un solo hilo de datos (1-Wire simplificado). Se comunica mediante el pin GPIO 4 del ESP32. Requiere una resistencia pull-up de 10 kΩ entre VCC y el pin de datos. La librería `DHT` de Adafruit abstrae la lectura.

- Rango de temperatura: −40 °C a +80 °C (precisión ±0.5 °C)
- Rango de humedad: 0–100 % HR (precisión ±2–5 %)
- Tiempo de muestreo mínimo: 2 segundos entre lecturas

#### BMP280 — Presión atmosférica y temperatura de respaldo

El BMP280 se comunica por I2C en la dirección `0x76`. Mide presión atmosférica y temperatura. En este sistema solo se utiliza la presión; la temperatura del DHT22 tiene mayor precisión para variables ambientales.

- Rango de presión: 300–1100 hPa (precisión ±1 hPa)
- Librería: `Adafruit_BMP280`

```cpp
// Librerías utilizadas
#include <DHT.h>
#include <Adafruit_BMP280.h>

#define DHT_PIN  4
#define DHT_TYPE DHT22
DHT dht(DHT_PIN, DHT_TYPE);
Adafruit_BMP280 bmp;

void leerMeteorologicos() {
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  float p = bmp.readPressure() / 100.0f;

  // Validación de rangos físicos
  bool t_ok = !isnan(t) && t > -40.0f && t < 80.0f;
  bool h_ok = !isnan(h) && h >= 0.0f  && h <= 100.0f;
  bool p_ok = p > 300.0f && p < 1100.0f;

  if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
    if (t_ok) temperatura = t;
    if (h_ok) humedad     = h;
    if (p_ok) presion     = p;
    xSemaphoreGive(datosMutex);
  }
  // Si la lectura es inválida, se conserva el último valor válido
}
```

#### Conexión del DHT22

| Pin DHT22 | Va a | Nota |
|---|---|---|
| VCC (pin 1) | 3.3V | — |
| DATA (pin 2) | GPIO 4 | Resistencia 10 kΩ entre VCC y DATA |
| NC (pin 3) | No conectar | — |
| GND (pin 4) | GND | — |

El BMP280 mantiene la misma conexión I2C del diseño original (SDA → GPIO 21, SCL → GPIO 22).

### Sub-módulo 1.3 — Sensor MQ-135 (gas)

El MQ-135 produce una señal analógica proporcional a la concentración de gases irritantes. El ADC del ESP32 resuelve 12 bits (0–4095). Se aplica una escala lineal como aproximación funcional para el prototipo; en una versión de producción se requeriría calibración con gas de referencia.

```cpp
void leerMQ135() {
  int adc = analogRead(MQ135_PIN);
  float ppm = map(adc, 0, 4095, 0, 500);
  if (xSemaphoreTake(datosMutex, pdMS_TO_TICKS(10))) {
    gas_ppm = ppm;
    xSemaphoreGive(datosMutex);
  }
}
```

---

## Módulo 2 — Procesamiento y lógica de fusión

### Descripción

Implementa el **algoritmo de fusión de sensores** que combina las tres fuentes de datos ambientales para clasificar la calidad del aire en cuatro niveles. La fusión considera no solo los valores individuales de contaminantes, sino también las condiciones meteorológicas que afectan la dispersión de contaminantes en la atmósfera.

### Niveles de calidad

| Nivel | Condición | Indicador |
|---|---|---|
| BUENA | Todos los parámetros normales | LED Verde |
| MODERADA | Un factor adverso leve | LED Amarillo |
| MALA | Múltiples factores adversos | LED Rojo + Buzzer breve |
| MUY MALA | Contaminación crítica en cualquier parámetro | LED Rojo + Alarma continua |

### Implementación

```cpp
void evaluarCalidadAire() {
  bool pm25_critico  = (pm25_ugm3 > PM25_MALO);      // > 55 µg/m³
  bool pm25_moderado = (pm25_ugm3 > PM25_MODERADO);  // > 35 µg/m³
  bool pm25_leve     = (pm25_ugm3 > PM25_BUENO);     // > 12 µg/m³

  bool gas_critico   = (gas_ppm > GAS_MALO);          // > 300 ppm
  bool gas_moderado  = (gas_ppm > GAS_MODERADO);      // > 150 ppm
  bool gas_leve      = (gas_ppm > GAS_BUENO);         // > 70 ppm

  // Condiciones meteorológicas desfavorables
  bool inversion_termica   = (temperatura > 30 && humedad < 40);
  bool presion_baja        = (presion < 730);  // Chía: ~2 560 m s.n.m.
  bool condicion_desfavorable = inversion_termica || presion_baja;

  // Algoritmo de fusión
  if (pm25_critico || gas_critico) {
    estadoActual = MUY_MALA;
  } else if ((pm25_moderado && gas_leve) ||
             (pm25_leve && gas_moderado) ||
             (pm25_moderado && condicion_desfavorable) ||
             (gas_moderado  && condicion_desfavorable)) {
    estadoActual = MALA;
  } else if (pm25_leve || gas_leve || condicion_desfavorable) {
    estadoActual = MODERADA;
  } else {
    estadoActual = BUENA;
  }

  guardarHistorico();
}
```

### Justificación de la lógica meteorológica

La inversión térmica ocurre cuando una capa de aire caliente atrapa los contaminantes cerca del suelo, impidiendo su dispersión vertical. Este fenómeno es frecuente en la Sabana de Bogotá durante las madrugadas y las mañanas. El sistema lo detecta cuando la temperatura supera los 30 °C con humedad relativa inferior al 40 %. La presión baja (< 730 hPa a ~2 560 m s.n.m.) indica condiciones de aire estancado que agravan la acumulación de contaminantes.

---

## Módulo 3 — Alertas físicas

### Descripción

Controla los actuadores físicos (LEDs y buzzer) en función del estado de calidad del aire. Permite también **desactivar el buzzer remotamente** a través del endpoint `/alarma/off` del servidor web.

```cpp
volatile bool alarmaActiva = true;

void activarAlertas() {
  digitalWrite(LED_VERDE,    LOW);
  digitalWrite(LED_AMARILLO, LOW);
  digitalWrite(LED_ROJO,     LOW);
  if (!alarmaActiva) { digitalWrite(BUZZER, LOW); return; }

  switch (estadoActual) {
    case BUENA:
      digitalWrite(LED_VERDE, HIGH);
      break;
    case MODERADA:
      digitalWrite(LED_AMARILLO, HIGH);
      break;
    case MALA:
      digitalWrite(LED_ROJO, HIGH);
      digitalWrite(BUZZER, HIGH); delay(100); digitalWrite(BUZZER, LOW);
      break;
    case MUY_MALA:
      digitalWrite(LED_ROJO, HIGH);
      digitalWrite(BUZZER, HIGH); delay(200); digitalWrite(BUZZER, LOW);
      delay(100);
      digitalWrite(BUZZER, HIGH); delay(200); digitalWrite(BUZZER, LOW);
      break;
  }
}
```

---

## Módulo 4 — Display OLED

### Descripción

Muestra en tiempo real los valores de todas las variables en la pantalla OLED SSD1306 de 128×64 píxeles. La información se organiza en seis líneas, maximizando la legibilidad con el tamaño de fuente disponible.

```
┌──────────────────┐
│ CALIDAD DEL AIRE │
│──────────────────│
│ PM2.5: 12 ug/m3  │
│ Gas:   45 ppm    │
│ Temp:  18.5C H:72│
│ Pres:  749 hPa   │
│ Estado: BUENA  ● │
└──────────────────┘
```

---

## Módulo 5 — Servidor web embebido y tablero de control

### Descripción

El ESP32 actúa como servidor HTTP en el puerto 80. El tablero de control es una página HTML autocontenida servida directamente desde la memoria del microcontrolador. El acceso está restringido a dispositivos conectados a la misma WLAN (restricción por red local, sin Internet).

### Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Sirve el tablero de control HTML completo |
| GET | `/datos` | Retorna JSON con el estado actual y el histórico |
| POST | `/alarma/off` | Desactiva el buzzer físico remotamente |

### Respuesta JSON de `/datos`

```json
{
  "pm25": 12.5,
  "gas": 45.0,
  "temperatura": 18.4,
  "humedad": 72.1,
  "presion": 749.3,
  "estado": "BUENA",
  "alarmaActiva": true,
  "historico": [
    { "t": 1712345600, "pm25": 11.2, "gas": 42.0, "estado": "BUENA" },
    { "t": 1712345602, "pm25": 12.1, "gas": 44.0, "estado": "BUENA" }
  ]
}
```

### Tablero de control — Características

- **Valores actuales:** PM2.5, gas, temperatura, humedad, presión, estado general con color semáforo.
- **Histórico:** Tabla con las últimas 30 lecturas, incluyendo timestamp y estado.
- **Botón de alarma:** Botón para desactivar el buzzer físico enviando `POST /alarma/off`.
- **Auto-refresh:** La página consulta `/datos` cada 3 segundos via JavaScript `fetch()` y actualiza los valores sin recargar la página.
- **Acceso restringido:** Solo dispositivos en la misma WLAN pueden resolver la IP del ESP32 y acceder al servidor.

### Módulo de histórico (array circular)

```cpp
#define HISTORICO_SIZE 30

struct Lectura {
  unsigned long timestamp;
  float pm25, gas, temperatura, humedad, presion;
  CalidadAire estado;
};

Lectura historico[HISTORICO_SIZE];
int historicoIdx = 0;
int historicoCount = 0;

void guardarHistorico() {
  historico[historicoIdx] = {
    millis() / 1000,
    pm25_ugm3, gas_ppm, temperatura, humedad, presion,
    estadoActual
  };
  historicoIdx = (historicoIdx + 1) % HISTORICO_SIZE;
  if (historicoCount < HISTORICO_SIZE) historicoCount++;
}
```

---

## Gestión de errores de hardware

| Fallo | Comportamiento del sistema |
|---|---|
| BMP280 no detectado al inicio | El sistema bloquea el arranque y muestra error en OLED hasta que el sensor responda |
| Lectura de DHT22 inválida (`isnan`) | Se descarta la lectura y se conserva el último valor válido de temperatura y humedad |
| Lectura de BMP280 fuera de rango | Se descarta y se conserva el último valor válido de presión |
| PMS5003 sin datos | La variable `pms_ok = false` se refleja en el OLED y en el dashboard; el sistema sigue operando |
| MQ-135 lectura ADC errática | El valor se actualiza en cada ciclo; no hay validación de rango (limitación identificada) |

> **Nota histórica:** El diseño original usaba un BME280. Durante el desarrollo se presentaron dos fallas consecutivas de ese componente (módulo incorrecto entregado por el proveedor el 14/04 y falla del módulo correcto el 16/04). La solución adoptada el 18/04 fue usar DHT22 + BMP280, que cubre las mismas variables. Ver [Actas de reunión](Actas) para el detalle completo.
