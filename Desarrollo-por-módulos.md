<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Desarrollo por módulos</h1>
<hr>
<h2>Visión general</h2>
<p>El firmware del sistema se divide en cinco módulos funcionales. Todas las responsabilidades están delegadas a <strong>cuatro tareas FreeRTOS</strong>; el <code>loop()</code> queda vacío y solo ejecuta un <code>vTaskDelay()</code>, cediendo el control completamente al scheduler del sistema operativo.</p>
<pre><code>┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ taskLeerSensores │  │ taskFusionDatos  │  │ taskActualizarD- │  │ taskServidorWeb  │
│   Core 0 — P2    │  │   Core 0 — P1    │  │  isplay Core0 P1 │  │   Core 1 — P1    │
│   cada 2 s       │  │   cada 3 s       │  │   cada 1 s       │  │   cada 10 ms     │
└──────────────────┘  └──────────────────┘  └──────────────────┘  └──────────────────┘
         │                     │                      │                      │
         └─────────────────────┴──────────────────────┘                      │
                    Variables globales compartidas                            │
                                                                    SPIFFS /historico.csv
</code></pre>
<blockquote>
<p><strong>Decisión de arquitectura:</strong> El servidor web corre en el Core 1 de forma exclusiva, evitando que las peticiones HTTP bloqueen la adquisición de sensores que corre en el Core 0. <code>taskLeerSensores</code> tiene prioridad 2 (la más alta), garantizando que la lectura nunca sea desplazada por las demás tareas.</p>
</blockquote>
<hr>
<h2>Módulo 1 — Adquisición de datos (<code>taskLeerSensores</code>)</h2>
<h3>Descripción</h3>
<p>Corre en el <strong>Core 0 con prioridad 2</strong>. Usa <code>vTaskDelayUntil()</code> en lugar de <code>vTaskDelay()</code>, lo que garantiza una frecuencia de muestreo fija de exactamente 2 segundos independientemente del tiempo que tarden las lecturas. También gestiona el <strong>período de precalentamiento del MQ-135</strong> (3 minutos) y la escritura periódica del histórico en SPIFFS (cada 60 segundos).</p>
<pre><code class="language-cpp">void taskLeerSensores(void *pvParameters) {
  TickType_t xLastWakeTime = xTaskGetTickCount();
  const TickType_t xFrequency = 2000 / portTICK_PERIOD_MS;

  while (1) {
    if (!precalentamiento_completo &amp;&amp;
        (millis() - tiempo_inicio &gt;= tiempo_precalentamiento)) {
      precalentamiento_completo = true;
      Serial.println("✅ MQ-135 precalentamiento completo");
    }

    leerBME280();
    leerMQ135();
    leerPMS5003();

    if (millis() - ultimo_guardado &gt; INTERVALO_GUARDADO) {
      guardarDatos();
      ultimo_guardado = millis();
    }

    vTaskDelayUntil(&amp;xLastWakeTime, xFrequency);
  }
}
</code></pre>
<h3>Sub-módulo 1.1 — Sensor PMS5003 (PM2.5 y PM10)</h3>
<p>El PMS5003 envía tramas de 32 bytes por UART a 9600 baud. Esta versión extrae tanto <strong>PM2.5</strong> (bytes 12–13) como <strong>PM10</strong> (bytes 14–15), ampliando la cobertura de contaminantes.</p>
<pre><code class="language-cpp">void leerPMS5003() {
  uint8_t buffer[32];
  int index = 0;
  bool frameStart = false;

  while (pmsSerial.available() &gt; 0) {
    uint8_t byte = pmsSerial.read();
    if (byte == 0x42 &amp;&amp; !frameStart) {
      buffer[index++] = byte;
      frameStart = true;
    } else if (frameStart) {
      buffer[index++] = byte;
      if (index &gt;= 32) {
        if (buffer[0] == 0x42 &amp;&amp; buffer[1] == 0x4D) {
          pm25 = (buffer[12] &lt;&lt; 8) | buffer[13];
          pm10 = (buffer[14] &lt;&lt; 8) | buffer[15];
        }
        index = 0; frameStart = false; break;
      }
    }
  }
  if (pm25 &gt; 500) pm25 = 0;
  if (pm10 &gt; 500) pm10 = 0;
}
</code></pre>
<h3>Sub-módulo 1.2 — Sensor BME280 (temperatura, humedad, presión)</h3>
<p>El <code>setup()</code> intenta la detección en <code>0x76</code> y, si falla, en <code>0x77</code> automáticamente, resolviendo el problema de dirección I2C que causó inconvenientes en iteraciones anteriores del desarrollo (ver <a href="https://claude.ai/chat/Actas">Actas de reunión</a>). Se configura el oversampling y el filtro IIR para mejorar la estabilidad de las lecturas.</p>
<pre><code class="language-cpp">// Detección automática de dirección en setup()
if (bme.begin(0x76, &amp;Wire)) {
  bme.setSampling(Adafruit_BME280::MODE_NORMAL,
                  Adafruit_BME280::SAMPLING_X2,
                  Adafruit_BME280::SAMPLING_X16,
                  Adafruit_BME280::SAMPLING_X1,
                  Adafruit_BME280::FILTER_X16,
                  Adafruit_BME280::STANDBY_MS_0_5);
} else bme.begin(0x77, &amp;Wire);
</code></pre>
<pre><code class="language-cpp">void leerBME280() {
  temperatura = bme.readTemperature();
  humedad     = bme.readHumidity();
  presion     = bme.readPressure() / 100.0F;

  if (isnan(temperatura) || temperatura &lt; -40 || temperatura &gt; 85) temperatura = 22.0;
  if (isnan(humedad)     || humedad &lt; 0       || humedad &gt; 100)    humedad = 50.0;
  if (isnan(presion)     || presion &lt; 300     || presion &gt; 1100)   presion = 753.0;
}
</code></pre>
<h3>Sub-módulo 1.3 — Sensor MQ-135 (gases — modelo físico real)</h3>
<p>Esta versión implementa el <strong>modelo matemático real del MQ-135</strong> basado en su curva característica logarítmica, en lugar de la escala lineal aproximada usada anteriormente. Usa la resistencia de carga (<code>RLOAD = 10 kΩ</code>), la resistencia base calibrada en aire limpio (<code>R0 = 41.2 kΩ</code>) y los coeficientes de la curva del datasheet. El rango válido es 400–5000 ppm de CO₂ equivalente.</p>
<pre><code class="language-cpp">#define RLOAD          10.0
#define R0             41.2
#define FACTOR_DIVISOR  3.0    // divisor de voltaje 20kΩ + 10kΩ
#define PARA           116.6020682
#define PARB            -2.769034857

void leerMQ135() {
  adc_mq135 = analogRead(MQ135_PIN);

  float voltaje_divisor = (adc_mq135 / 4095.0) * 3.3;
  float voltaje_real    = voltaje_divisor * FACTOR_DIVISOR;
  float rs              = ((5.0 * RLOAD) / voltaje_real) - RLOAD;
  float ratio           = rs / R0;
  gas_ppm               = PARA * pow(ratio, PARB);

  if (gas_ppm &lt; 400)  gas_ppm = 400;
  if (gas_ppm &gt; 5000) gas_ppm = 5000;

  if (!precalentamiento_completo) gas_ppm = 400;
}
</code></pre>
<blockquote>
<p><strong>Mejora respecto a la versión anterior:</strong> El <code>map(adc, 0, 4095, 0, 500)</code> fue reemplazado por el modelo físico real. Los valores ahora representan CO₂ equivalente estimado en ppm, con rango 400–5000 ppm.</p>
</blockquote>
<hr>
<h2>Módulo 2 — Lógica de fusión (<code>taskFusionDatos</code>)</h2>
<h3>Descripción</h3>
<p>Corre cada 3 segundos en el Core 0. Evalúa <strong>cinco variables independientes</strong> (PM2.5, gas, temperatura, humedad, presión) y clasifica la calidad del aire por conteo de parámetros adversos.</p>
<h3>Umbrales</h3>

Variable | Buena | Moderada | Mala
-- | -- | -- | --
PM2.5 (µg/m³) | ≤ 12 | 12–35 | > 35
Gas (ppm) | ≤ 800 | 800–1200 | > 1200
Temperatura (°C) | 18–24 | 10–32 | < 10 o > 32
Humedad (%) | 40–60 | 30–70 | < 30 o > 70
Presión (hPa) | 745–760 | 735–770 | < 735 o > 770

</body></html><!--EndFragment-->
</body>
</html># Desarrollo por módulos

---

## Visión general

El firmware del sistema se divide en cinco módulos funcionales. Todas las responsabilidades están delegadas a **cuatro tareas FreeRTOS**; el `loop()` queda vacío y solo ejecuta un `vTaskDelay()`, cediendo el control completamente al scheduler del sistema operativo.

```
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ taskLeerSensores │  │ taskFusionDatos  │  │ taskActualizarD- │  │ taskServidorWeb  │
│   Core 0 — P2    │  │   Core 0 — P1    │  │  isplay Core0 P1 │  │   Core 1 — P1    │
│   cada 2 s       │  │   cada 3 s       │  │   cada 1 s       │  │   cada 10 ms     │
└──────────────────┘  └──────────────────┘  └──────────────────┘  └──────────────────┘
         │                     │                      │                      │
         └─────────────────────┴──────────────────────┘                      │
                    Variables globales compartidas                            │
                                                                    SPIFFS /historico.csv
```

> **Decisión de arquitectura:** El servidor web corre en el Core 1 de forma exclusiva, evitando que las peticiones HTTP bloqueen la adquisición de sensores que corre en el Core 0. `taskLeerSensores` tiene prioridad 2 (la más alta), garantizando que la lectura nunca sea desplazada por las demás tareas.

---

## Módulo 1 — Adquisición de datos (`taskLeerSensores`)

### Descripción

Corre en el **Core 0 con prioridad 2**. Usa `vTaskDelayUntil()` en lugar de `vTaskDelay()`, lo que garantiza una frecuencia de muestreo fija de exactamente 2 segundos independientemente del tiempo que tarden las lecturas. También gestiona el **período de precalentamiento del MQ-135** (3 minutos) y la escritura periódica del histórico en SPIFFS (cada 60 segundos).

```cpp
void taskLeerSensores(void *pvParameters) {
  TickType_t xLastWakeTime = xTaskGetTickCount();
  const TickType_t xFrequency = 2000 / portTICK_PERIOD_MS;

  while (1) {
    if (!precalentamiento_completo &&
        (millis() - tiempo_inicio >= tiempo_precalentamiento)) {
      precalentamiento_completo = true;
      Serial.println("✅ MQ-135 precalentamiento completo");
    }

    leerBME280();
    leerMQ135();
    leerPMS5003();

    if (millis() - ultimo_guardado > INTERVALO_GUARDADO) {
      guardarDatos();
      ultimo_guardado = millis();
    }

    vTaskDelayUntil(&xLastWakeTime, xFrequency);
  }
}
```

### Sub-módulo 1.1 — Sensor PMS5003 (PM2.5 y PM10)

El PMS5003 envía tramas de 32 bytes por UART a 9600 baud. Esta versión extrae tanto **PM2.5** (bytes 12–13) como **PM10** (bytes 14–15), ampliando la cobertura de contaminantes.

```cpp
void leerPMS5003() {
  uint8_t buffer[32];
  int index = 0;
  bool frameStart = false;

  while (pmsSerial.available() > 0) {
    uint8_t byte = pmsSerial.read();
    if (byte == 0x42 && !frameStart) {
      buffer[index++] = byte;
      frameStart = true;
    } else if (frameStart) {
      buffer[index++] = byte;
      if (index >= 32) {
        if (buffer[0] == 0x42 && buffer[1] == 0x4D) {
          pm25 = (buffer[12] << 8) | buffer[13];
          pm10 = (buffer[14] << 8) | buffer[15];
        }
        index = 0; frameStart = false; break;
      }
    }
  }
  if (pm25 > 500) pm25 = 0;
  if (pm10 > 500) pm10 = 0;
}
```

### Sub-módulo 1.2 — Sensor BME280 (temperatura, humedad, presión)

El `setup()` intenta la detección en `0x76` y, si falla, en `0x77` automáticamente, resolviendo el problema de dirección I2C que causó inconvenientes en iteraciones anteriores del desarrollo (ver [[Actas de reunión](https://claude.ai/chat/Actas)](Actas)). Se configura el oversampling y el filtro IIR para mejorar la estabilidad de las lecturas.

```cpp
// Detección automática de dirección en setup()
if (bme.begin(0x76, &Wire)) {
  bme.setSampling(Adafruit_BME280::MODE_NORMAL,
                  Adafruit_BME280::SAMPLING_X2,
                  Adafruit_BME280::SAMPLING_X16,
                  Adafruit_BME280::SAMPLING_X1,
                  Adafruit_BME280::FILTER_X16,
                  Adafruit_BME280::STANDBY_MS_0_5);
} else bme.begin(0x77, &Wire);
```

```cpp
void leerBME280() {
  temperatura = bme.readTemperature();
  humedad     = bme.readHumidity();
  presion     = bme.readPressure() / 100.0F;

  if (isnan(temperatura) || temperatura < -40 || temperatura > 85) temperatura = 22.0;
  if (isnan(humedad)     || humedad < 0       || humedad > 100)    humedad = 50.0;
  if (isnan(presion)     || presion < 300     || presion > 1100)   presion = 753.0;
}
```

### Sub-módulo 1.3 — Sensor MQ-135 (gases — modelo físico real)

Esta versión implementa el **modelo matemático real del MQ-135** basado en su curva característica logarítmica, en lugar de la escala lineal aproximada usada anteriormente. Usa la resistencia de carga (`RLOAD = 10 kΩ`), la resistencia base calibrada en aire limpio (`R0 = 41.2 kΩ`) y los coeficientes de la curva del datasheet. El rango válido es 400–5000 ppm de CO₂ equivalente.

```cpp
#define RLOAD          10.0
#define R0             41.2
#define FACTOR_DIVISOR  3.0    // divisor de voltaje 20kΩ + 10kΩ
#define PARA           116.6020682
#define PARB            -2.769034857

void leerMQ135() {
  adc_mq135 = analogRead(MQ135_PIN);

  float voltaje_divisor = (adc_mq135 / 4095.0) * 3.3;
  float voltaje_real    = voltaje_divisor * FACTOR_DIVISOR;
  float rs              = ((5.0 * RLOAD) / voltaje_real) - RLOAD;
  float ratio           = rs / R0;
  gas_ppm               = PARA * pow(ratio, PARB);

  if (gas_ppm < 400)  gas_ppm = 400;
  if (gas_ppm > 5000) gas_ppm = 5000;

  if (!precalentamiento_completo) gas_ppm = 400;
}
```

> **Mejora respecto a la versión anterior:** El `map(adc, 0, 4095, 0, 500)` fue reemplazado por el modelo físico real. Los valores ahora representan CO₂ equivalente estimado en ppm, con rango 400–5000 ppm.

---

## Módulo 2 — Lógica de fusión (`taskFusionDatos`)

### Descripción

Corre cada 3 segundos en el Core 0. Evalúa **cinco variables independientes** (PM2.5, gas, temperatura, humedad, presión) y clasifica la calidad del aire por conteo de parámetros adversos.

### Umbrales

| Variable | Buena | Moderada | Mala |
|---|---|---|---|
| PM2.5 (µg/m³) | ≤ 12 | 12–35 | > 35 |
| Gas (ppm) | ≤ 800 | 800–1200 | > 1200 |
| Temperatura (°C) | 18–24 | 10–32 | < 10 o > 32 |
| Humedad (%) | 40–60 | 30–70 | < 30 o > 70 |
| Presión (hPa) | 745–760 | 735–770 | < 735 o > 770 |

### Algoritmo de fusión por conteo

```cpp
void calcularCalidadAire() {
  int parametros_malos     = 0;
  int parametros_moderados = 0;

  if (pm25 > PM25_MODERADA_MAX)                         parametros_malos++;
  else if (pm25 > PM25_BUENA_MAX)                       parametros_moderados++;

  if (gas_ppm > GAS_MODERADA_MAX)                       parametros_malos++;
  else if (gas_ppm > GAS_BUENA_MAX)                     parametros_moderados++;

  if (temperatura < TEMP_MODERADA_MIN ||
      temperatura > TEMP_MODERADA_MAX)                  parametros_malos++;
  else if (temperatura < TEMP_BUENA_MIN ||
           temperatura > TEMP_BUENA_MAX)                parametros_moderados++;

  if (humedad < HUM_MODERADA_MIN ||
      humedad > HUM_MODERADA_MAX)                       parametros_malos++;
  else if (humedad < HUM_BUENA_MIN ||
           humedad > HUM_BUENA_MAX)                     parametros_moderados++;

  if (presion < PRES_MODERADA_MIN ||
      presion > PRES_MODERADA_MAX)                      parametros_malos++;
  else if (presion < PRES_BUENA_MIN ||
           presion > PRES_BUENA_MAX)                    parametros_moderados++;

  if      (parametros_malos >= 2)                              estado_calidad = "MUY MALA";
  else if (parametros_malos == 1 || parametros_moderados >= 3) estado_calidad = "MALA";
  else if (parametros_moderados >= 1)                          estado_calidad = "MODERADA";
  else                                                         estado_calidad = "BUENA";
}
```

> **Diferencia con la versión anterior:** La fusión anterior usaba condiciones binarias meteorológicas como modificadores. Esta versión evalúa las cinco variables en igualdad de condiciones, haciendo el sistema más robusto ante valores extremos de cualquier parámetro.

---

## Módulo 3 — Alertas físicas (`actualizarAlertas`)

El buzzer usa un patrón **no bloqueante** basado en `millis()`, eliminando los `delay()` de la versión anterior que bloqueaban la tarea entera. El nivel MALA alterna el buzzer cada 1000 ms; el nivel MUY MALA cada 500 ms.

```cpp
void actualizarAlertas() {
  if (estado_calidad == "BUENA") {
    digitalWrite(LED_VERDE, HIGH); digitalWrite(LED_AMARILLO, LOW);
    digitalWrite(LED_ROJO, LOW);   digitalWrite(BUZZER_PIN, LOW);
  } else if (estado_calidad == "MODERADA") {
    digitalWrite(LED_VERDE, LOW);  digitalWrite(LED_AMARILLO, HIGH);
    digitalWrite(LED_ROJO, LOW);   digitalWrite(BUZZER_PIN, LOW);
  } else if (estado_calidad == "MALA") {
    digitalWrite(LED_ROJO, HIGH);
    static unsigned long ultimo_beep = 0;
    if (millis() - ultimo_beep > 1000) {
      digitalWrite(BUZZER_PIN, !digitalRead(BUZZER_PIN));
      ultimo_beep = millis();
    }
  } else {
    digitalWrite(LED_ROJO, HIGH);
    static unsigned long ultimo_beep = 0;
    if (millis() - ultimo_beep > 500) {
      digitalWrite(BUZZER_PIN, !digitalRead(BUZZER_PIN));
      ultimo_beep = millis();
    }
  }
}
```

---

## Módulo 4 — Display OLED (`taskActualizarDisplay`)

Corre cada 1 segundo. Muestra temperatura, humedad, PM2.5, gas y el estado en texto grande cuando el nombre tiene 8 caracteres o menos.

```
┌────────────────┐
│ IoT Air Quality│
│ ────────────── │
│ T: 18.4 C      │
│ H: 72 %        │
│ PM2.5: 12 ug/m3│
│ Gas: 420 ppm   │
│ BUENA          │  ← TextSize 2 si cabe
└────────────────┘
```

---

## Módulo 5 — Servidor web embebido (`taskServidorWeb`)

### Modo WiFi — Access Point

> **Cambio respecto al diseño original:** Esta versión configura el ESP32 en modo **Access Point (AP)** en lugar de conectarse a una WLAN existente. El ESP32 genera su propia red WiFi.

| Parámetro | Valor |
|---|---|
| SSID | `IoT_AirQuality` |
| Contraseña WiFi | `sabana2026` |
| IP del ESP32 | `192.168.4.1` (fija) |
| URL de acceso | `http://192.168.4.1` |

La restricción de acceso se implementa mediante la contraseña del AP: solo dispositivos que conozcan `sabana2026` pueden conectarse y acceder al dashboard.

### Autenticación HTTP por cookie

El endpoint `/dashboard` verifica la presencia de la cookie `auth=ok` antes de servir el contenido. Si no existe, redirige a `/login`.

| Usuario | Contraseña |
|---|---|
| `admin` | `sabana123` |

### Endpoints

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/` | No | Página de bienvenida con estado rápido |
| GET | `/dashboard` | Sí (cookie) | Dashboard con gráficas Chart.js |
| GET | `/api/datos` | No | JSON con valores actuales |
| GET | `/api/historico` | No | JSON con histórico desde SPIFFS |
| POST | `/login` | — | Recibe `user` y `pass`, setea cookie |

### Respuesta JSON de `/api/datos`

```json
{
  "temperatura": 18.4,
  "humedad": 72.0,
  "presion": 748.5,
  "pm25": 12.1,
  "gas": 420.0,
  "estado": "BUENA",
  "timestamp": 125430
}
```

### Dashboard — Características

- Tarjetas individuales para cada variable con actualización cada 3 segundos via `fetch('/api/datos')`.
- Gráfica en tiempo real (Chart.js) con las últimas 20 lecturas de temperatura, humedad y PM2.5.
- Histórico persistente en SPIFFS (`/historico.csv`), escrito cada 60 segundos y recuperado entre reinicios.

### Persistencia en SPIFFS

```cpp
void guardarDatos() {
  File file = SPIFFS.open("/historico.csv", FILE_APPEND);
  if (file) {
    file.print(millis()); file.print(",");
    file.print(temperatura); file.print(",");
    file.print(humedad);     file.print(",");
    file.print(presion);     file.print(",");
    file.print(pm25);        file.print(",");
    file.print(gas_ppm);     file.print(",");
    file.println(estado_calidad);
    file.close();
  }
}
```

> **Mejora respecto a la versión anterior:** El array circular en RAM (30 lecturas, perdidas al reiniciar) fue reemplazado por SPIFFS, que persiste entre reinicios y almacena hasta el límite de la partición del ESP32 (~1.5 MB por defecto).

---

## Gestión de errores de hardware

| Fallo | Comportamiento del sistema |
|---|---|
| BME280 no detectado en 0x76 | Intenta automáticamente en 0x77; si falla, opera con valores de respaldo (22 °C, 50 %, 753 hPa) |
| Lectura de BME280 inválida | Se sustituye por el valor de respaldo correspondiente |
| PMS5003 sin datos | `pm25` y `pm10` quedan en 0; el sistema sigue operando |
| MQ-135 en precalentamiento | Reporta 400 ppm fijo durante los primeros 3 minutos |
| SPIFFS no disponible | El sistema opera sin persistencia; datos solo en RAM durante la sesión |