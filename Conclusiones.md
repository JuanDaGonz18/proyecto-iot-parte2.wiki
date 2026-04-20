# Conclusiones, retos y trabajo futuro

---

## 1. Conclusiones

### Sobre el sistema desarrollado

Se desarrolló un prototipo funcional de sistema IoT para monitoreo de calidad del aire que cumple con todos los requisitos mínimos establecidos en el reto:

- **Medición multi-sensor:** el sistema integra cuatro fuentes de datos ambientales (PM2.5 y PM10 por UART, temperatura/humedad/presión por I2C, y gas por ADC con modelo físico real) en un único nodo ESP32.
- **Hilos de medición independientes (FreeRTOS):** la adquisición, la fusión de datos, la actualización del display y el servidor web corren en cuatro tareas FreeRTOS distribuidas entre los dos núcleos del ESP32, garantizando que ninguna función bloquee a las demás.
- **Notificación in situ:** el sistema emite alertas físicas inmediatas mediante LEDs de tres colores, buzzer con patrones diferenciados por nivel (no bloqueante) y pantalla OLED con actualización cada segundo, permitiendo conocer el estado del aire sin ningún dispositivo adicional.
- **Tablero de control local:** el ESP32 opera en modo Access Point y aloja un servidor web embebido accesible en `http://192.168.4.1`. El tablero incluye tarjetas de valores actuales, gráfica en tiempo real con Chart.js, histórico persistente en SPIFFS y autenticación HTTP por cookie. Solo dispositivos que conozcan la contraseña del AP pueden acceder.
- **Lógica de fusión por conteo:** el algoritmo evalúa cinco parámetros independientes (PM2.5, gas, temperatura, humedad, presión) y clasifica la calidad del aire en cuatro niveles según el número de parámetros adversos, demostrando mayor robustez que enfoques de umbral único.
- **Persistencia de datos:** el histórico se almacena en SPIFFS (`/historico.csv`) cada 60 segundos y sobrevive a los reinicios del ESP32, lo que permite auditar el comportamiento del sistema a lo largo del tiempo.

### Sobre el proceso de diseño

El proceso de diseño iterativo fue fundamental para llegar al sistema final. La arquitectura de cuatro tareas FreeRTOS surgió de la necesidad de que el servidor web no bloqueara la adquisición de sensores, problema que se manifestó durante las primeras pruebas con la arquitectura de una sola tarea. La distribución entre Core 0 (sensores, fusión, display) y Core 1 (servidor web) resultó en un sistema estable sin reinicios por watchdog en todas las pruebas realizadas.

El uso del modelo físico real del MQ-135 (curva Rs/R0) en lugar de una escala lineal es una de las mejoras técnicas más significativas respecto al diseño inicial, permitiendo reportar concentraciones estimadas de CO₂ equivalente en un rango físicamente plausible de 400–5000 ppm.

### Sobre las limitaciones

El prototipo tiene limitaciones claras que se reconocen explícitamente: el valor de R0 del MQ-135 (41.2 kΩ) fue tomado de valores de referencia típicos de la literatura y no fue calibrado individualmente con gas de referencia en el campus de Chía. Los valores de PM2.5 del PMS5003 no fueron validados contra un monitor certificado. Estas limitaciones son inherentes al contexto de un prototipo académico de bajo costo y están completamente documentadas en la [Autoevaluación](Autoevaluacion).

---

## 2. Retos durante el desarrollo

| Reto | Descripción | Cómo se resolvió |
|---|---|---|
| Sensor incorrecto entregado (14/abr) | El proveedor entregó un BMP280 en lugar del BME280 solicitado; los módulos son físicamente idénticos y el error solo se detectó al intentar leer la humedad | Se adaptó el código para operar con BMP280, documentando la limitación |
| Falla del BME280 correcto (16/abr) | El BME280 adquirido por internet funcionó inicialmente pero dejó de responder en el bus I2C durante las pruebas. Causa probable: falla del módulo | Se adoptó la combinación DHT22 + BMP280 como solución definitiva, cubriendo las mismas tres variables meteorológicas |
| Dirección I2C variable entre módulos | Distintos módulos BME280/BMP280 responden en 0x76 o 0x77 según el estado del pin SDO, lo que causaba fallos de detección | Se implementó detección automática: el `setup()` intenta 0x76 y, si falla, intenta 0x77 |
| Lecturas erráticas del MQ-135 en arranque | Durante los primeros minutos de operación el sensor reportaba valores de 2000–5000 ppm en aire limpio, generando falsas alarmas | Se implementó un período de precalentamiento de 3 minutos con valor fijo de 400 ppm durante ese tiempo |
| HTML del dashboard demasiado grande para `String` | Generar el HTML completo con Chart.js como una sola `String` en Arduino saturaba la RAM del ESP32 y causaba reinicios | Se fragmentó la generación del HTML en múltiples funciones (`generarHTML()`, `generarDashboardHTML()`) y se utilizó `ArduinoJson` para el JSON |
| Buzzer bloqueaba las tareas FreeRTOS | La implementación original usaba `delay()` para los patrones del buzzer, bloqueando la tarea de alertas y retrasando el servidor web | Se reemplazó por un patrón no bloqueante basado en `millis()` con variable `static` |

---

## 3. Trabajo futuro

### Corto plazo

- **Calibración individual del MQ-135** con gas de referencia en el campus de Chía para determinar el valor real de R0 del sensor específico utilizado, en lugar del valor típico de la literatura.
- **Validación cruzada del PMS5003** colocando el prototipo junto a un monitor de partículas certificado durante 24–48 horas para caracterizar el error sistemático del sensor en las condiciones del campus.
- **Compensación de temperatura en el MQ-135** usando las lecturas del BME280 para corregir la deriva que introduce la temperatura ambiente en la resistencia del sensor.

### Mediano plazo

- **Migración a AsyncWebServer** para soportar múltiples clientes simultáneos sin bloqueo, reemplazando la librería `WebServer.h` que es de un solo hilo.
- **Gestión del tamaño de SPIFFS:** implementar rotación del archivo `/historico.csv` para evitar que crezca indefinidamente y agote la partición del ESP32.
- **Red de nodos distribuidos:** replicar el prototipo en tres o cuatro puntos del campus y construir un dashboard centralizado que agregue las lecturas de todos los nodos en una sola vista.
- **Notificaciones push:** integrar un broker MQTT para enviar alertas a dispositivos móviles cuando se superen umbrales críticos, complementando el dashboard local.

### Largo plazo

- **Integración con la red SIATA o IDEAM** para comparar automáticamente las lecturas del prototipo con los datos de la estación oficial más cercana y calcular el índice de correlación.
- **Algoritmos de predicción** para anticipar eventos de contaminación a partir del histórico acumulado en SPIFFS, usando técnicas de series temporales o machine learning ligero ejecutable en el ESP32 [4].
- **Reemplazo del MQ-135** por sensores electroquímicos específicos para NO₂ y O₃, que son los contaminantes de mayor relevancia en la región Sabana Centro según estudios de la CAR [2].

---

## Referencias

[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," *Infobae*, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 6-abr-2026].

[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," *Cambio Colombia*, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota. [Accedido: 6-abr-2026].

[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," *Greenpeace*, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 6-abr-2026].

[4] M. Terán, J. Aranda y H. Carrillo, "IoT-based System for Indoor Location using Bluetooth Low Energy," in *2017 IEEE CONIELECOMP*, Cholula, México, 2017, pp. 1–6. [En línea]. Disponible en: IEEE Xplore. [Accedido: 6-abr-2026].
