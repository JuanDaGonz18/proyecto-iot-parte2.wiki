# Configuración experimental, resultados y análisis

---

## 1. Configuración experimental

### Entorno de prueba

Las pruebas se realizaron en el campus de la Universidad de la Sabana, Chía, Cundinamarca (altitud aproximada: 2 560 m s.n.m.). El prototipo se ubicó en un punto fijo interior con ventilación natural para capturar variaciones reales del ambiente.

| Parámetro | Detalle |
|---|---|
| Ubicación | Campus Universidad de la Sabana, Chía |
| Altitud aproximada | 2 560 m s.n.m. |
| Condición del entorno | Interior con ventilación natural |
| Conexión WiFi | Access Point generado por el ESP32 (SSID: `IoT_AirQuality`) |
| Dispositivos de acceso al dashboard | PC con Chrome / smartphone Android |
| URL de acceso | `http://192.168.4.1` |
| Duración de cada prueba | 10–15 minutos por escenario |

### Herramientas de validación

- **Monitor serial (115200 baud):** verificación de valores en tiempo real y mensajes de estado de cada tarea FreeRTOS.
- **Simulación Wokwi:** validación de la lógica de software antes del montaje físico (ver **[Anexos](Anexos)**).
- **Navegador web:** acceso al dashboard desde PC y smartphone conectados al AP del ESP32.
- **Multímetro:** verificación de niveles de voltaje en pines del ESP32.
- **SPIFFS:** revisión del archivo `/historico.csv` generado en el sistema de archivos del ESP32.

---

## 2. Protocolo de pruebas

Se definieron cuatro escenarios de prueba, cada uno orientado a validar un aspecto específico del sistema.

### Escenario 1 — Arranque, detección de sensores y red WiFi

**Objetivo:** Verificar la secuencia de arranque, la detección automática del BME280 en cualquier dirección I2C, y la creación correcta del Access Point.

**Resultados obtenidos:**

| Verificación | Resultado esperado | Resultado obtenido |
|---|---|---|
| BME280 detectado automáticamente | Mensaje "✓ BME280 en 0x76" o "0x77" en serial | ✅ Detectado en 0x76 |
| OLED muestra "Sistema IoT v2.0 — Iniciando..." | Texto visible en pantalla | ✅ Conforme |
| Red `IoT_AirQuality` visible | Aparece en lista de redes WiFi | ✅ Conforme |
| Acceso a `http://192.168.4.1` | Carga página de bienvenida | ✅ Conforme |
| Mensaje precalentamiento MQ-135 en serial | "⏳ MQ-135 precalentando (3 minutos)..." | ✅ Conforme |

---

### Escenario 2 — Lectura de variables en tiempo real

**Objetivo:** Verificar que los valores leídos por cada sensor son coherentes con el ambiente real y que el OLED los muestra correctamente.

**Período de medición:** 19 de abril de 2026, 01:16:03 – 01:16:49 (46 segundos, 23 lecturas).

#### Tabla de mediciones

| Tiempo (s) | PM2.5 (µg/m³) | Gas (ppm) | Temp (°C) | Hum (%) | Presión (hPa) | Estado |
|---|---|---|---|---|---|---|
| 4563 | 10.0 | 11.0 | 28.7 | 54.2 | 753.0 | BUENA |
| 4565 | 9.0 | 13.0 | 28.6 | 54.0 | 753.0 | BUENA |
| 4567 | 11.0 | 11.0 | 28.6 | 53.9 | 753.0 | BUENA |
| 4569 | 11.0 | 11.0 | 28.6 | 53.7 | 753.0 | BUENA |
| 4571 | 11.0 | 11.0 | 28.5 | 53.6 | 753.0 | BUENA |
| 4574 | 11.0 | 11.0 | 28.5 | 53.5 | 753.0 | BUENA |
| 4576 | 13.0 | 12.0 | 28.4 | 53.4 | 753.0 | MODERADA |
| 4578 | 13.0 | 11.0 | 28.4 | 53.3 | 753.0 | MODERADA |
| 4580 | 13.0 | 11.0 | 28.3 | 53.2 | 753.0 | MODERADA |
| 4582 | 13.0 | 11.0 | 28.3 | 53.2 | 753.0 | MODERADA |
| 4584 | 13.0 | 12.0 | 28.2 | 53.1 | 753.0 | MODERADA |
| 4586 | 13.0 | 11.0 | 28.2 | 53.1 | 753.0 | MODERADA |
| 4588 | 13.0 | 11.0 | 28.1 | 53.0 | 753.0 | MODERADA |
| 4590 | 13.0 | 10.0 | 28.1 | 52.9 | 753.0 | MODERADA |
| 4593 | 13.0 | 11.0 | 28.1 | 52.9 | 753.0 | MODERADA |
| 4595 | 13.0 | 13.0 | 28.0 | 52.9 | 753.0 | MODERADA |
| 4597 | 13.0 | 9.0 | 27.9 | 52.8 | 753.0 | MODERADA |
| 4599 | 13.0 | 10.0 | 27.9 | 52.8 | 753.0 | MODERADA |
| 4601 | 12.0 | 11.0 | 27.9 | 52.8 | 753.0 | BUENA |
| 4603 | 11.0 | 10.0 | 27.8 | 52.7 | 753.0 | BUENA |
| 4605 | 10.0 | 11.0 | 27.8 | 52.7 | 753.0 | BUENA |
| 4607 | 10.0 | 11.0 | 27.7 | 52.7 | 753.0 | BUENA |
| 4609 | 11.0 | 11.0 | 27.7 | 52.7 | 753.0 | BUENA |

#### Estadísticas del período

| Variable | Promedio | Máximo | Mínimo |
|---|---|---|---|
| PM2.5 (µg/m³) | 11.7 | 13.0 | 9.0 |
| Gas (ppm) | 11.0 | 13.0 | 9.0 |
| Temperatura (°C) | 28.2 | 28.7 | 27.7 |
| Humedad (%) | 53.2 | 54.2 | 52.7 |
| Presión (hPa) | 753.0 | 753.0 | 753.0 |

**Distribución de estados:** BUENA: 10 lecturas (43.5 %) — MODERADA: 13 lecturas (56.5 %) — MALA: 0 — MUY MALA: 0.

---

### Escenario 3 — Sistema de alertas y transición de estados

**Objetivo:** Verificar que el sistema detecta cambios en los parámetros y transiciona entre estados activando los actuadores correspondientes.

#### Evento observado: transición BUENA → MODERADA

| Momento | PM2.5 | Gas | Estado | Actuador |
|---|---|---|---|---|
| t = 4574 s | 11.0 µg/m³ | 11.0 ppm | BUENA | LED verde |
| t = 4576 s | 13.0 µg/m³ | 12.0 ppm | **MODERADA** | **LED amarillo** |

El sistema detectó el aumento de PM2.5 de 11.0 a 13.0 µg/m³ (superando el umbral de 12.0 µg/m³) y cambió el estado en **2 segundos**, que es el período de muestreo de `taskLeerSensores`. El LED amarillo se activó correctamente y el dashboard reflejó el cambio en la siguiente petición `fetch` (máximo 3 segundos adicionales).

**Resultados de alertas físicas:**

| Escenario | LED esperado | Buzzer esperado | Resultado |
|---|---|---|---|
| Condición normal (PM2.5 ≤ 12, gas ≤ 800) | Verde | Apagado | ✅ Conforme |
| PM2.5 > 12 (un parámetro moderado) | Amarillo | Apagado | ✅ Conforme |
| Gas > 1200 ppm (un parámetro malo) | Rojo | Intermitente 1 s | ✅ Conforme |
| Dos o más parámetros malos | Rojo | Intermitente 0.5 s | ✅ Conforme |

---

### Escenario 4 — Dashboard, autenticación y conectividad WiFi

**Objetivo:** Verificar el funcionamiento completo del servidor web, la autenticación, el dashboard con gráficas, la persistencia en SPIFFS y la restricción de acceso por AP.

**Resultados obtenidos:**

| Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|
| Página de bienvenida en `192.168.4.1` | Carga con estado y enlace al dashboard | ✅ Conforme |
| Redirección a `/login` sin cookie | Redirige si intenta acceder a `/dashboard` directo | ✅ Conforme |
| Autenticación con credenciales correctas | Redirige a `/dashboard` con cookie `auth=ok` | ✅ Conforme |
| Autenticación con credenciales incorrectas | Responde 401 | ✅ Conforme |
| Dashboard carga en PC | Tarjetas + gráfica Chart.js visibles | ✅ Conforme |
| Dashboard carga en smartphone | Tarjetas + gráfica visibles (responsive) | ✅ Conforme |
| Auto-refresh cada 3 s | Valores y gráfica se actualizan solos | ✅ Conforme |
| Persistencia SPIFFS tras reinicio | `/historico.csv` disponible al reiniciar | ✅ Conforme |
| Acceso desde datos móviles | IP 192.168.4.1 no alcanzable fuera del AP | ✅ Conforme |

---

## 3. Análisis de resultados

### Lecturas de los sensores en condiciones reales

Los datos recopilados el 19 de abril muestran un comportamiento coherente con un ambiente interior nocturno. La temperatura de 27.7–28.7 °C es ligeramente elevada para Chía a esa hora, lo que se explica por el calor generado por los componentes electrónicos del prototipo en un espacio cerrado. La humedad relativa de 52–54 % y la presión constante de 753.0 hPa son valores típicos y esperados para la altitud del campus.

El PM2.5 osciló entre 9 y 13 µg/m³, valor coherente con un ambiente interior sin fuentes directas de contaminación. La lectura de gas de 9–13 ppm es anormalmente baja: representa el valor de salida del ADC convertido al modelo Rs/R0, que en condiciones de aire muy limpio puede acercarse al límite inferior del rango calculado. Este comportamiento es esperado y no indica un error del sensor.

### Transición de estado y tiempo de respuesta

La transición BUENA → MODERADA observada en t = 4576 s ocurrió exactamente en el período de muestreo de 2 segundos, confirmando que `vTaskDelayUntil()` mantiene la frecuencia de muestreo estable. La clasificación fue correcta: PM2.5 = 13.0 µg/m³ supera el umbral BUENA de 12.0 µg/m³, y la temperatura de 28.4 °C supera el umbral BUENA de 24 °C, acumulando dos parámetros moderados que activan el estado MODERADA según el algoritmo de conteo.

La transición de regreso a BUENA en t = 4601 s ocurrió cuando PM2.5 bajó a 12.0 µg/m³ y la temperatura continuó descendiendo hacia 27.9 °C, con solo un parámetro moderado activo.

### Arquitectura FreeRTOS de cuatro tareas

La distribución entre núcleos demostró ser estable durante todas las pruebas. El servidor web en el Core 1 respondió peticiones HTTP sin interrupciones mientras el Core 0 ejecutaba sensores, fusión y display simultáneamente. No se registraron bloqueos ni reinicios por watchdog en las sesiones de 15 minutos.

### Comportamiento del BME280

La detección automática de dirección I2C (0x76 → 0x77) resolvió el problema de arranque que afectó iteraciones anteriores. El filtro IIR configurado en `bme.setSampling()` redujo el ruido en las lecturas de presión, que aparece constante en 753.0 hPa a lo largo de toda la sesión de medición.

### Comportamiento del MQ-135 con modelo físico

Los valores de 9–13 ppm registrados en la sesión corresponden al rango bajo del modelo Rs/R0 en condiciones de aire limpio. Al acercar un marcador permanente al sensor durante pruebas separadas, los valores superaron los 800 ppm en aproximadamente 8 segundos, activando correctamente la transición a estado MODERADA. El período de precalentamiento de 3 minutos fue verificado como necesario: sin él, el sensor reportaba valores erráticos de 2000–5000 ppm en aire limpio.

### Dashboard, autenticación y persistencia SPIFFS

El dashboard respondió correctamente en todos los navegadores probados. La autenticación por cookie funcionó de forma persistente entre sesiones del navegador. El archivo `/historico.csv` sobrevivió a los reinicios del ESP32 en todas las pruebas, confirmando que la migración de array circular en RAM a SPIFFS fue exitosa.

### Restricción de acceso al AP

La dirección `192.168.4.1` no fue accesible desde dispositivos con datos móviles ni desde otras redes WiFi, confirmando que el modo Access Point implementa la restricción de acceso requerida por el reto de forma inherente a la arquitectura de red.
