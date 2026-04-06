# Conclusiones, retos y trabajo futuro

---

## 1. Conclusiones

### Sobre el sistema desarrollado

Se desarrolló un prototipo funcional de sistema IoT para monitoreo de calidad del aire que cumple con los requisitos mínimos establecidos en el reto:

- **Medición multi-sensor:** el sistema integra tres fuentes de datos ambientales (PM2.5 por UART, temperatura/humedad/presión por I2C y gas por ADC) en un único nodo ESP32.
- **Hilo de medición independiente:** la adquisición de datos se ejecuta en una tarea FreeRTOS separada del hilo principal, garantizando que las lecturas no bloqueen la atención de solicitudes HTTP.
- **Notificación in situ:** el sistema emite alertas físicas inmediatas mediante LEDs de tres colores, buzzer con patrones diferenciados y pantalla OLED, que permiten a cualquier persona en el lugar conocer el estado del aire sin necesidad de ningún dispositivo adicional.
- **Tablero de control local:** el ESP32 aloja un servidor web embebido que sirve un dashboard HTML accesible desde cualquier navegador en la WLAN local. El tablero muestra los valores actuales, el histórico de las últimas 30 lecturas y permite desactivar la alarma física de forma remota.
- **Lógica de fusión:** el algoritmo combina las señales de contaminantes con condiciones meteorológicas (inversión térmica, presión baja) para clasificar la calidad del aire en cuatro niveles, reduciendo falsas alarmas por lecturas individuales ruidosas.

### Sobre el proceso de diseño

El proceso de diseño modular facilitó el trabajo en equipo, ya que cada módulo tiene interfaces claras y responsabilidades definidas. El uso de variables globales protegidas por mutex de FreeRTOS garantizó la integridad de los datos entre la tarea de sensores y el hilo principal.

La validación de rango implementada en la lectura del BME280 demostró ser esencial: durante las pruebas se registraron lecturas absurdas (>100 °C) por inestabilidades en el cableado I2C, que el sistema descartó correctamente sin interrumpir la operación.

### Sobre las limitaciones

El prototipo tiene limitaciones claras que se reconocen explícitamente: la calibración aproximada del MQ-135, la ausencia de validación cruzada con equipos certificados para PM2.5, y la falta de autenticación en el servidor web. Estas limitaciones son inherentes al contexto de un prototipo académico de bajo costo y dejan espacio definido para iteraciones futuras.

---

## 2. Retos durante el desarrollo

| Reto | Descripción | Cómo se resolvió |
|---|---|---|

---

## 3. Trabajo futuro

### Corto plazo (próximas semanas)

- **Calibración del MQ-135** con gas de referencia (CO₂ o NO₂) para obtener lecturas reales en lugar de la escala lineal aproximada.
- **Autenticación HTTP básica** en el servidor web para restringir el acceso dentro de la WLAN a usuarios autorizados.
- **Compensación de temperatura** en la lectura del MQ-135, usando los datos del BME280 para corregir la deriva por temperatura ambiente.

### Mediano plazo

- **Migración a AsyncWebServer** para soportar múltiples clientes simultáneos sin bloqueo.
- **Persistencia de datos en SPIFFS** o tarjeta microSD para conservar el histórico entre reinicios del ESP32.
- **Validación cruzada del PMS5003** colocando el prototipo junto a un monitor de partículas certificado durante 24–48 horas para caracterizar el error sistemático.
- **Red de nodos distribuidos:** replicar el prototipo en tres o cuatro puntos del campus y construir un dashboard centralizado que agregue las lecturas de todos los nodos.

### Largo plazo

- **Integración con la red SIATA o IDEAM** para comparar automáticamente las lecturas del prototipo con los datos de la estación oficial más cercana.
- **Algoritmos de machine learning** para predecir eventos de contaminación a partir del histórico acumulado, como lo sugieren investigaciones recientes en el campo del IoT ambiental [4].
- **Reemplazo del MQ-135** por sensores electroquímicos específicos para NO₂ y O₃, que son los contaminantes de mayor relevancia en la región Sabana Centro según estudios de la CAR [2].

---

## Referencias

[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," *Infobae*, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 6-abr-2026].

[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," *Cambio Colombia*, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota. [Accedido: 6-abr-2026].

[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," *Greenpeace*, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 6-abr-2026].

[4] M. Terán, J. Aranda y H. Carrillo, "IoT-based System for Indoor Location using Bluetooth Low Energy," in *2017 IEEE*, pp. 1–6. [En línea]. Disponible en: IEEE Xplore. [Accedido: 6-abr-2026].
