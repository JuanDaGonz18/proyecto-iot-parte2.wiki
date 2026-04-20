# Solución propuesta

---

## 1. Restricciones de diseño identificadas

### Técnicas
- El microcontrolador utilizado es el **ESP32**, que integra procesador dual-core Xtensa LX6, WiFi 802.11 b/g/n y Bluetooth. No se utilizó Raspberry Pi, conforme a las restricciones del reto.
- La medición de sensores se ejecuta desde un **hilo independiente** (FreeRTOS Task), separado del hilo principal de ejecución, cumpliendo el requisito de ISR o hilo diferenciado.
- La comunicación con el sensor PMS5003 se realiza por **UART** (Serial2 del ESP32, pines 16 y 17); el BME280 y el OLED SSD1306 se comunican por **I2C** (SDA=21, SCL=22); el MQ-135 se lee por entrada **analógica** (pin 32).
- El tablero de control se aloja en un **servidor web embebido dentro del ESP32**, accesible solo desde la WLAN local. No se utiliza MQTT ni servicios en la nube.
- La restricción de acceso al tablero se implementa a nivel de red: solo dispositivos conectados a la misma WLAN pueden resolver la IP del ESP32 y acceder al servidor.

### Económicas
- El presupuesto del prototipo se limitó al uso de componentes disponibles en el laboratorio de la universidad o de bajo costo en el mercado local colombiano.
- Se priorizaron sensores de prototipado rápido (MQ-135) frente a sensores electroquímicos certificados (NO₂, O₃), que superan el presupuesto disponible para un prototipo académico.

### Regulatorias
- Los umbrales de calidad del aire utilizados se basan en los lineamientos de la **Organización Mundial de la Salud (OMS, 2021)** y la normativa colombiana **Resolución 2254 de 2017** del Ministerio de Ambiente.
- El sistema no reemplaza las estaciones de monitoreo oficiales; se propone como complemento de vigilancia comunitaria.

### De espacio
- El prototipo está diseñado para instalación en un punto fijo del campus. El tamaño del enclosure no fue optimizado en esta fase.

### De escalabilidad
- La arquitectura permite replicar el nodo ESP32 en múltiples puntos del campus. El tablero de control puede adaptarse para agregar múltiples nodos en una iteración futura.

### Temporales
- El tiempo de desarrollo fue de aproximadamente tres semanas, entre el 28 de marzo y el 20 de abril de 2026.

---

## 2. Arquitectura propuesta

### Diagrama de bloques — Hardware

```
┌─────────────────────────────────────────────────────────────┐
│                        NODO IoT                             │
│                                                             │
│  [PMS5003]──UART──►│                    │──I2C──►[OLED]    │
│  [BME280] ──I2C───►│      ESP32         │──GPIO─►[LED V]   │
│  [MQ-135] ──ADC───►│   (WiFi + CPU)     │──GPIO─►[LED A]   │
│                     │                    │──GPIO─►[LED R]   │
│                     │                    │──GPIO─►[BUZZER]  │
│                     │                    │──WiFi─►[WLAN]    │
└─────────────────────────────────────────────────────────────┘
                                │
                           WiFi (LAN)
                                │
                    ┌───────────▼───────────┐
                    │   TABLERO DE CONTROL   │
                    │  (navegador web, LAN)  │
                    │  PC / Smartphone       │
                    └───────────────────────┘
```

### Diagrama de bloques — Software

```
┌──────────────────────────────────────────────────────┐
│                   FIRMWARE ESP32                     │
│                                                      │
│  ┌─────────────────┐    ┌──────────────────────────┐ │
│  │  FreeRTOS Task  │    │     Loop principal        │ │
│  │  (sensorTask)   │    │                          │ │
│  │                 │    │  ┌────────────────────┐  │ │
│  │  leerPMS5003()  │    │  │  evaluarCalidad()  │  │ │
│  │  leerBME280()   │───►│  │  activarAlertas()  │  │ │
│  │  leerMQ135()    │    │  │  actualizarOLED()  │  │ │
│  │                 │    │  │  guardarHistorico()│  │ │
│  │  (cada 2 s)     │    │  └────────────────────┘  │ │
│  └─────────────────┘    │                          │ │
│                          │  ┌────────────────────┐  │ │
│                          │  │   WebServer HTTP   │  │ │
│                          │  │   GET  /           │  │ │
│                          │  │   GET  /datos      │  │ │
│                          │  │   POST /alarma/off │  │ │
│                          │  └────────────────────┘  │ │
│                          └──────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## 3. Criterios de diseño establecidos

| Criterio | Valor / Decisión |
|---|---|
| Frecuencia de muestreo | 1 lectura cada 2 segundos |
| Umbral PM2.5 bueno | ≤ 12 µg/m³ (OMS 2021) |
| Umbral PM2.5 moderado | 12–35 µg/m³ |
| Umbral PM2.5 malo | 35–55 µg/m³ |
| Umbral PM2.5 crítico | > 55 µg/m³ |
| Umbral gas bueno | ≤ 70 ppm |
| Umbral gas moderado | 70–150 ppm |
| Umbral gas crítico | > 300 ppm |
| Presión baja (Chía, 2 560 m s.n.m.) | < 730 hPa |
| Inversión térmica | Temp > 30 °C y Humedad < 40 % |
| Histórico en memoria | Últimas 30 lecturas (array circular) |
| Acceso al dashboard | Solo red WLAN local (no Internet) |
| Protocolo web | HTTP en puerto 80, sin MQTT |

---

## 4. Diagramas UML

### 4.1 Diagrama de casos de uso

```
        ┌─────────────────────────────────────────┐
        │              Sistema IoT                │
        │                                         │
        │  ┌───────────────────────────────────┐  │
        │  │  Monitorear calidad del aire      │  │
        │  └───────────────────────────────────┘  │
        │  ┌───────────────────────────────────┐  │
        │  │  Recibir alerta in situ           │  │
        │  └───────────────────────────────────┘  │
        │  ┌───────────────────────────────────┐  │
        │  │  Consultar tablero de control     │◄─────── Autoridad/Usuario (LAN)
        │  └───────────────────────────────────┘  │
        │  ┌───────────────────────────────────┐  │
        │  │  Ver histórico de variables       │  │
        │  └───────────────────────────────────┘  │
        │  ┌───────────────────────────────────┐  │
        │  │  Desactivar alarma física         │  │
        │  └───────────────────────────────────┘  │
        └─────────────────────────────────────────┘
```

### 4.2 Diagrama de secuencia — Flujo principal

```
FreeRTOS Task    Sensores     Variables     Loop principal    WebServer     Cliente (LAN)
      │               │           globales        │               │               │
      │──leerPMS()───►│               │            │               │               │
      │◄──pm25_ugm3───│               │            │               │               │
      │──leerBME()───►│               │            │               │               │
      │◄──temp,hum,p──│               │            │               │               │
      │──leerMQ()────►│               │            │               │               │
      │◄──gas_ppm─────│               │            │               │               │
      │───────────────────────────────►            │               │               │
      │           escribe vars globales            │               │               │
      │               │               │            │               │               │
      │               │               │◄───────────│               │               │
      │               │               │  lee vars  │               │               │
      │               │               │            │──evaluar()────►               │
      │               │               │            │──activarAlertas()             │
      │               │               │            │──actualizarOLED()             │
      │               │               │            │──guardarHistorico()           │
      │               │               │            │               │               │
      │               │               │            │               │◄──GET /───────│
      │               │               │            │               │──sirve HTML──►│
      │               │               │            │               │◄──GET /datos──│
      │               │               │            │               │──sirve JSON──►│
      │               │               │            │               │◄──POST /alarma/off
      │               │               │            │◄──apaga buzzer│               │
```

### 4.3 Diagrama de estados — Calidad del aire

```
        ┌──────────────┐
        │   INICIO     │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐   PM2.5 > 12 o Gas > 70     ┌──────────────┐
        │    BUENA     │──────────────────────────────►│  MODERADA    │
        │  LED Verde   │                               │ LED Amarillo │
        └──────────────┘◄──────────────────────────────└──────────────┘
               ▲          condiciones normales                │
               │                                             │ PM2.5 > 35 + gas_leve
               │                                             │ o múltiples factores
               │                                             ▼
               │                                      ┌──────────────┐
               │         condiciones normales          │    MALA      │
               │◄──────────────────────────────────────│ LED Rojo +   │
               │                                       │ Buzzer breve │
               │                                       └──────┬───────┘
               │                                             │ PM2.5 > 55
               │                                             │ o Gas > 300
               │                                             ▼
               │                                      ┌──────────────┐
               │         condiciones normales          │  MUY MALA   │
               └───────────────────────────────────────│ LED Rojo +   │
                                                       │ Alarma cont. │
                                                       └──────────────┘
```
### 4.4 Diagrama de Componentes
<img width="1239" height="534" alt="diagram-export-4-19-2026-7_27_02-PM" src="https://github.com/user-attachments/assets/7984f85d-cccc-480e-8216-1f6ead7da2df" />

---


## 5. Esquemático de hardware

> El esquemático completo en formato Wokwi/Fritzing se encuentra en los **[Anexos](Anexos)**.

### Tabla de conexiones

| Componente | Pin componente | Pin ESP32 | Protocolo |
|---|---|---|---|
| PMS5003 | TX | GPIO 16 (RX2) | UART |
| PMS5003 | RX | GPIO 17 (TX2) | UART |
| PMS5003 | VCC | 5V | — |
| PMS5003 | GND | GND | — |
| BME280 | SDA | GPIO 21 | I2C |
| BME280 | SCL | GPIO 22 | I2C |
| BME280 | VCC | 3.3V | — |
| BME280 | GND | GND | — |
| MQ-135 | AO | GPIO 32 | ADC |
| MQ-135 | VCC | 5V | — |
| MQ-135 | GND | GND | — |
| OLED SSD1306 | SDA | GPIO 21 | I2C |
| OLED SSD1306 | SCL | GPIO 22 | I2C |
| OLED SSD1306 | VCC | 3.3V | — |
| LED Verde | Ánodo | GPIO 26 | GPIO |
| LED Amarillo | Ánodo | GPIO 27 | GPIO |
| LED Rojo | Ánodo | GPIO 14 | GPIO |
| Buzzer | + | GPIO 25 | GPIO |

*Todos los LEDs llevan resistencia de 220 Ω en serie.*

---

## 6. Estándares de diseño de ingeniería aplicados

| Estándar | Aplicación |
|---|---|
| **IEEE 802.11 b/g/n** | Protocolo WiFi utilizado por el ESP32 para la WLAN |
| **I2C (NXP UM10204)** | Bus de comunicación para BME280 y OLED SSD1306 |
| **UART (EIA-232)** | Comunicación serial con el sensor PMS5003 |
| **HTTP/1.1 (RFC 7230)** | Protocolo del servidor web embebido |
| **OMS Guidelines 2021** | Umbrales de calidad del aire para PM2.5 |
| **Resolución 2254/2017 MADS** | Normativa colombiana de calidad del aire |
| **FreeRTOS** | Sistema operativo en tiempo real para gestión de tareas concurrentes |
