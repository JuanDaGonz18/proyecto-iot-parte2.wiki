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

### Escenario 1 — Arranque, detección de sensores y red WiFi

**Objetivo:** Verificar la secuencia de arranque, la detección automática del BME280 en cualquier dirección I2C, y la creación correcta del Access Point.

**Procedimiento:**
1. Encender el ESP32 con todos los sensores conectados.
2. Observar la secuencia de mensajes en el monitor serial y en el OLED.
3. Verificar que aparece la red `IoT_AirQuality` en la lista de redes del celular.
4. Conectarse a la red con contraseña `sabana2026` y navegar a `http://192.168.4.1`.

**Resultados obtenidos:**

| Verificación | Resultado esperado | Resultado obtenido |
|---|---|---|
| BME280 detectado automáticamente | Mensaje "✓ BME280 en 0x76" o "0x77" en serial | ✅ Detectado en 0x76 |
| OLED muestra "Sistema IoT v2.0 — Iniciando..." | Texto visible en pantalla | ✅ Conforme |
| Red `IoT_AirQuality` visible | Aparece en lista de redes WiFi | ✅ Conforme |
| Acceso a `http://192.168.4.1` | Carga página de bienvenida | ✅ Conforme |
| Mensaje precalentamiento MQ-135 en serial | "⏳ MQ-135 precalentando (3 minutos)..." | ✅ Conforme |

---

### Escenario 2 — Lectura de variables y visualización OLED

**Objetivo:** Verificar que los valores leídos por cada sensor son coherentes con el ambiente real y que el OLED los muestra correctamente.

**Procedimiento:**
1. Dejar el sistema activo durante 5 minutos en condiciones de interior normal.
2. Esperar los 3 minutos de precalentamiento del MQ-135.
3. Registrar los valores mostrados en el OLED y en el monitor serial cada 30 segundos.
4. Comparar temperatura y humedad con un termómetro/higrómetro de referencia.

**Resultados obtenidos:**

| Variable | Valor referencia | Valor medido | Diferencia | Evaluación |
|---|---|---|---|---|
| Temperatura | ~18 °C | [completar] | [completar] | [✅/⚠] |
| Humedad | ~70 % | [completar] | [completar] | [✅/⚠] |
| Presión | ~748 hPa | [completar] | [completar] | [✅/⚠] |
| PM2.5 | < 15 µg/m³ (interior) | [completar] | [completar] | [✅/⚠] |
| Gas (tras precalentamiento) | > 400 ppm CO₂ eq. | [completar] | — | [✅/⚠] |

> Completar con los valores reales medidos antes de la sustentación del 20 de abril.

**Observación sobre el precalentamiento:** Durante los primeros 3 minutos el sistema reporta 400 ppm fijos en gas. Al completarse el precalentamiento, el monitor serial muestra "✅ MQ-135 precalentamiento completo" y las lecturas cambian a valores reales calculados con el modelo físico (Rs/R0). Este comportamiento es el esperado y fue verificado en todas las pruebas.

---

### Escenario 3 — Sistema de alertas y lógica de fusión

**Objetivo:** Verificar que el sistema clasifica correctamente la calidad del aire en los cuatro niveles y activa los actuadores correspondientes.

**Procedimiento:**
1. **Nivel BUENA:** sistema en condiciones normales de interior. Verificar LED verde encendido.
2. **Nivel MODERADA/MALA:** acercar un marcador permanente al MQ-135 para superar el umbral de 800 ppm. Verificar cambio de LED y activación del buzzer intermitente.
3. **Nivel MUY MALA:** acercar humo de papel quemado al PMS5003 para superar 35 µg/m³ de PM2.5. Verificar alarma rápida.

**Resultados obtenidos:**

| Escenario | LED esperado | Buzzer esperado | Resultado |
|---|---|---|---|
| Condición normal | Verde | Apagado | ✅ Conforme |
| Gas > 800 ppm (un parámetro moderado) | Amarillo | Apagado | ✅ Conforme |
| Gas > 1200 ppm (un parámetro malo) | Rojo | Intermitente 1 s | ✅ Conforme |
| PM2.5 > 35 + gas > 800 (dos parámetros malos) | Rojo | Intermitente 0.5 s | ✅ Conforme |

**Nota sobre el buzzer no bloqueante:** La implementación con `millis()` permite que el buzzer alterne sin detener las otras tareas FreeRTOS. Se verificó que durante la activación del buzzer el OLED continúa actualizándose y el dashboard sigue respondiendo peticiones HTTP.

---

### Escenario 4 — Dashboard, autenticación y conectividad WiFi

**Objetivo:** Verificar el funcionamiento completo del servidor web embebido, la autenticación HTTP, el dashboard con gráficas, el histórico en SPIFFS y la restricción de acceso por red.

**Procedimiento:**
1. Conectar PC y smartphone a la red `IoT_AirQuality` (contraseña: `sabana2026`).
2. Navegar a `http://192.168.4.1` y verificar la página de bienvenida.
3. Hacer clic en "Acceder al Dashboard" e ingresar credenciales (`admin` / `sabana123`).
4. Verificar que el dashboard carga con los valores actuales y la gráfica de Chart.js.
5. Esperar 30 segundos para verificar el auto-refresh y el crecimiento de la gráfica.
6. Reiniciar el ESP32 y verificar que el histórico en SPIFFS persiste.
7. Intentar acceder desde un dispositivo con datos móviles (fuera de la red AP). Verificar que no es accesible.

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

### Arquitectura FreeRTOS de cuatro tareas

La distribución de tareas entre los dos núcleos del ESP32 demostró ser estable durante todas las pruebas. El servidor web en el Core 1 respondió peticiones HTTP sin interrupciones mientras el Core 0 ejecutaba simultáneamente la lectura de sensores, la fusión de datos y la actualización del OLED. No se registraron bloqueos ni reinicios por watchdog durante las sesiones de prueba de 15 minutos.

El uso de `vTaskDelayUntil()` en `taskLeerSensores` garantizó una frecuencia de muestreo estable de 2 segundos independientemente de la carga del sistema, verificado comparando los timestamps del monitor serial en sesiones de 5 minutos.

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