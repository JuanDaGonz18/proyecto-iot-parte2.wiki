# Uso de Inteligencia Artificial

> Esta sección cumple con el requisito del enunciado del reto que exige documentar el uso de herramientas de Inteligencia Artificial en el desarrollo del proyecto.

---

## 1. Herramientas consultadas

Se explica a detalle que se le pidió a Claude ya que no deja compartir el link.

| Herramienta        | Proveedor  | Uso principal |
|-------------------|-----------|--------------|
| Claude Sonnet 4.6 | Anthropic | Estructura y redacción de la Wiki, análisis de la rúbrica, revisión y generación del código, tabla de conexiones de hardware, guión del video, actualización de páginas tras cambios de hardware y código |

### Proceso de validación general

1. **Comparación con fuentes primarias:**  
   Toda información técnica fue contrastada con datasheets de fabricantes (Plantower, Bosch, Espressif), documentación oficial de librerías (Adafruit, Arduino-ESP32, ArduinoJson) y normativa oficial (OMS 2021, Resolución 2254/2017 MADS Colombia).

2. **Prueba en hardware:**  
   Todo código generado con asistencia de IA fue compilado, cargado al ESP32 y probado físicamente. El código final (`monitor_cLI.ino`) fue escrito y modificado por el equipo; Claude proveyó la base y la estructura.

3. **Revisión por el equipo:**  
   Los tres integrantes revisaron el contenido de la Wiki antes de publicarlo, corrigiendo imprecisiones, ajustando los resultados a los datos reales medidos y adaptando el lenguaje al contexto académico del proyecto.

---

## 4. Declaración de uso responsable

El equipo utilizó Claude como asistente de diseño, redacción y depuración, no como reemplazo del proceso de aprendizaje ni del trabajo técnico. Las decisiones de diseño (elección de sensores, arquitectura FreeRTOS, modo Access Point, modelo físico del MQ-135) fueron tomadas y validadas por el equipo. El código final fue probado, modificado y apropiado por los integrantes. Las respuestas de IA fueron siempre revisadas, validadas contra fuentes primarias y ajustadas antes de su uso en el proyecto.