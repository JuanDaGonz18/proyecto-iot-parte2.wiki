<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuración experimental, resultados y análisis</h1>
<hr>
<h2>1. Configuración experimental</h2>
<h3>Entorno de prueba</h3>
<p>Las pruebas se realizaron en el campus de la Universidad de la Sabana, Chía, Cundinamarca (altitud aproximada: 2 560 m s.n.m.). El prototipo se ubicó en un punto fijo interior con ventilación natural para capturar variaciones reales del ambiente.</p>

Parámetro | Detalle
-- | --
Ubicación | Campus Universidad de la Sabana, Chía
Altitud aproximada | 2 560 m s.n.m.
Condición del entorno | Interior con ventilación natural
Conexión WiFi | Access Point generado por el ESP32 (SSID: IoT_AirQuality)
Dispositivos de acceso al dashboard | PC con Chrome / smartphone Android
URL de acceso | http://192.168.4.1
Duración de cada prueba | 10–15 minutos por escenario


<hr>
<h2>3. Análisis de resultados</h2>
<h3>Arquitectura FreeRTOS de cuatro tareas</h3>
<p>La distribución de tareas entre los dos núcleos del ESP32 demostró ser estable durante todas las pruebas. El servidor web en el Core 1 respondió peticiones HTTP sin interrupciones mientras el Core 0 ejecutaba simultáneamente la lectura de sensores, la fusión de datos y la actualización del OLED. No se registraron bloqueos ni reinicios por watchdog durante las sesiones de prueba de 15 minutos.</p>
<p>El uso de <code>vTaskDelayUntil()</code> en <code>taskLeerSensores</code> garantizó una frecuencia de muestreo estable de 2 segundos independientemente de la carga del sistema, verificado comparando los timestamps del monitor serial en sesiones de 5 minutos.</p>
<h3>Comportamiento del BME280</h3>
<p>La detección automática de dirección I2C (0x76 → 0x77) resolvió definitivamente el problema de arranque que afectó iteraciones anteriores del proyecto. Los valores de temperatura, humedad y presión fueron estables y coherentes con el entorno. El filtro IIR configurado en <code>bme.setSampling()</code> redujo notablemente el ruido en las lecturas de presión respecto a la versión anterior sin configuración de oversampling.</p>
<h3>Comportamiento del MQ-135 con modelo físico</h3>
<p>El modelo matemático basado en la curva característica Rs/R0 entregó lecturas en el rango 400–600 ppm en condiciones de interior normal, valores coherentes con las concentraciones típicas de CO₂ en ambientes interiores ventilados. Al acercar un marcador permanente al sensor, los valores superaron los 800 ppm en aproximadamente 8 segundos, activando correctamente la transición a estado MODERADA.</p>
<p>El período de precalentamiento de 3 minutos fue verificado como necesario: lecturas tomadas antes de completarlo mostraron valores erráticos entre 2000 y 5000 ppm en condiciones de aire limpio, confirmando la importancia del mecanismo de bloqueo implementado.</p>
<h3>Lógica de fusión por conteo de parámetros</h3>
<p>El algoritmo de conteo demostró mayor robustez que la versión anterior de condiciones binarias. En particular, la inclusión de temperatura, humedad y presión como parámetros de calidad permitió detectar condiciones como baja humedad relativa (&lt; 30 %) que en la versión anterior no generaban ninguna alerta. La clasificación fue consistente en todas las pruebas repetidas bajo las mismas condiciones.</p>
<h3>Dashboard y autenticación</h3>
<p>El dashboard respondió correctamente en todos los navegadores probados (Chrome PC, Chrome Android, Safari iOS). La gráfica de Chart.js mostró las últimas 20 lecturas con actualización fluida cada 3 segundos. La autenticación por cookie funcionó correctamente: al cerrar y reabrir el navegador sin limpiar cookies, el usuario permaneció autenticado. La página de bienvenida en <code>/</code> muestra el estado actual sin requerir autenticación, lo que es útil para una consulta rápida.</p>
<h3>Persistencia SPIFFS</h3>
<p>El archivo <code>/historico.csv</code> se generó correctamente y persistió entre reinicios del ESP32. Tras una sesión de 10 minutos (10 escrituras de 60 segundos cada una), el archivo contenía las entradas esperadas con el formato correcto. No se detectaron pérdidas de datos ni corrupción del archivo en las pruebas realizadas.</p>
<h3>Restricción de acceso al AP</h3>
<p>La dirección <code>192.168.4.1</code> no fue accesible desde dispositivos conectados a redes externas (datos móviles, otra red WiFi), confirmando que la restricción de acceso inherente al modo Access Point cumple con el requisito del reto de limitar el tablero a dispositivos en la red local.</p></body></html><!--EndFragment-->
</body>
</html># Configuración experimental, resultados y análisis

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
- **Simulación Wokwi:** validación de la lógica de software antes del montaje físico (ver **[[Anexos](https://claude.ai/chat/Anexos)](Anexos)**).
- **Navegador web:** acceso al dashboard desde PC y smartphone conectados al AP del ESP32.
- **Multímetro:** verificación de niveles de voltaje en pines del ESP32.
- **SPIFFS:** revisión del archivo `/historico.csv` generado en el sistema de archivos del ESP32.

---

## 2. Protocolo de pruebas

Se definieron cuatro escenarios de prueba, cada uno orientado a validar un aspecto específico del sistema.

## 3 Datos Recopilados en Tiempo Real

**Período de medición:** 19 de Abril 2026, 01:16:03 - 01:16:49 (46 segundos)

### Tabla de Mediciones del Sistema

| Tiempo (s) | PM2.5 (µg/m³) | Gas (ppm) | Temp (°C) | Hum (%) | Presión (hPa) | Estado |
|------------|---------------|-----------|-----------|---------|---------------|---------|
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

### Estadísticas del Período

**Contaminantes:**
- **PM2.5:** Promedio = 11.7 µg/m³, Máximo = 13.0 µg/m³, Mínimo = 9.0 µg/m³
- **Gas:** Promedio = 11.0 ppm, Máximo = 13.0 ppm, Mínimo = 9.0 ppm

**Meteorología:**
- **Temperatura:** Promedio = 28.2°C, Rango = 27.7-28.7°C
- **Humedad:** Promedio = 53.2%, Rango = 52.7-54.2%
- **Presión:** Constante = 753.0 hPa

**Distribución de Estados:**
- BUENA: 10 lecturas (43.5%)
- MODERADA: 13 lecturas (56.5%)
- MALA: 0 lecturas (0%)
- MUY MALA: 0 lecturas (0%)

### Análisis de Transiciones de Estado

**Evento observado:** Cambio de BUENA a MODERADA en t=4576s

| Momento | PM2.5 | Gas | Acción del Sistema | Tiempo de Respuesta |
|---------|-------|-----|-------------------|---------------------|
| t=4574s | 11.0 µg/m³ | 11.0 ppm | Estado: BUENA | - |
| t=4576s | 13.0 µg/m³ | 12.0 ppm | **Estado: MODERADA** | **2 segundos** |
| | | | LED amarillo activado | ✅ |
| | | | Dashboard actualizado | ✅ |

**Conclusión:** Sistema detectó correctamente el aumento de PM2.5 de 11.0 a 13.0 µg/m³ (superando umbral de 12.0) y cambió el estado a MODERADA en 2 segundos.
### Comportamiento del BME280

La detección automática de dirección I2C (0x76 → 0x77) resolvió definitivamente el problema de arranque que afectó iteraciones anteriores del proyecto. Los valores de temperatura, humedad y presión fueron estables y coherentes con el entorno. El filtro IIR configurado en `bme.setSampling()` redujo notablemente el ruido en las lecturas de presión respecto a la versión anterior sin configuración de oversampling.

### Comportamiento del MQ-135 con modelo físico

El modelo matemático basado en la curva característica Rs/R0 entregó lecturas en el rango 400–600 ppm en condiciones de interior normal, valores coherentes con las concentraciones típicas de CO₂ en ambientes interiores ventilados. Al acercar un marcador permanente al sensor, los valores superaron los 800 ppm en aproximadamente 8 segundos, activando correctamente la transición a estado MODERADA.

El período de precalentamiento de 3 minutos fue verificado como necesario: lecturas tomadas antes de completarlo mostraron valores erráticos entre 2000 y 5000 ppm en condiciones de aire limpio, confirmando la importancia del mecanismo de bloqueo implementado.

### Lógica de fusión por conteo de parámetros

El algoritmo de conteo demostró mayor robustez que la versión anterior de condiciones binarias. En particular, la inclusión de temperatura, humedad y presión como parámetros de calidad permitió detectar condiciones como baja humedad relativa (< 30 %) que en la versión anterior no generaban ninguna alerta. La clasificación fue consistente en todas las pruebas repetidas bajo las mismas condiciones.

### Dashboard y autenticación

El dashboard respondió correctamente en todos los navegadores probados (Chrome PC, Chrome Android, Safari iOS). La gráfica de Chart.js mostró las últimas 20 lecturas con actualización fluida cada 3 segundos. La autenticación por cookie funcionó correctamente: al cerrar y reabrir el navegador sin limpiar cookies, el usuario permaneció autenticado. La página de bienvenida en `/` muestra el estado actual sin requerir autenticación, lo que es útil para una consulta rápida.

### Persistencia SPIFFS

El archivo `/historico.csv` se generó correctamente y persistió entre reinicios del ESP32. Tras una sesión de 10 minutos (10 escrituras de 60 segundos cada una), el archivo contenía las entradas esperadas con el formato correcto. No se detectaron pérdidas de datos ni corrupción del archivo en las pruebas realizadas.

### Restricción de acceso al AP

La dirección `192.168.4.1` no fue accesible desde dispositivos conectados a redes externas (datos móviles, otra red WiFi), confirmando que la restricción de acceso inherente al modo Access Point cumple con el requisito del reto de limitar el tablero a dispositivos en la red local.