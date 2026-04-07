# Uso de Inteligencia Artificial

> Esta sección cumple con el requisito del enunciado del reto que exige documentar el uso de herramientas de Inteligencia Artificial en el desarrollo del proyecto.

---

## 1. Herramientas consultadas

| Herramienta | Proveedor | Uso principal |
|---|---|---|
| **Claude (Sonnet)** | Anthropic | Revisión del código, estructura de la Wiki, generación de contenido base de documentación, análisis de la rúbrica |

---

## 2. Prompts e instrucciones utilizadas

### 2.1 Claude — Estructura y contenido de la Wiki

**Prompt utilizado:**
> "Tenemos un proyecto IoT para la Universidad de la Sabana, Challenge #2 de la materia Internet de las Cosas 2026-1. El sistema usa ESP32 + PMS5003 + BME280 + MQ-135 + OLED + LEDs + Buzzer. Debe tener WiFi, servidor web embebido, tablero de control en WLAN local, hilo FreeRTOS para sensores y acceso restringido. La Wiki debe quedar en español y cubrir todas las secciones del enunciado: resumen, solución propuesta con restricciones de diseño, UML, esquemático, desarrollo por módulos, resultados, autoevaluación, conclusiones, uso de IA y anexos. Los integrantes son Juan David González, Jorge Luis Alarcón y Jaime Andrés Olarte. Dame el contenido completo en Markdown para copiar y pegar en GitHub."

**Enlace de conversación:** 

### 2.2 Claude — Revisión del código del Challenge #1

**Prompt utilizado:**
> "Este es el código del Ch1. ¿Qué hay que cambiar para cumplir los requisitos del Ch2? [código pegado]"

**Uso:** El equipo recibió una lista de cambios necesarios (FreeRTOS task, WiFi, WebServer, histórico, endpoint /alarma/off) y los implementó manualmente, validando cada uno en el hardware físico.

---

## 3. Validación de las respuestas de IA

El equipo aplicó el siguiente proceso de validación para cada respuesta recibida de las herramientas de IA:

| Respuesta de IA | Método de validación | ¿Se aceptó? |
|---|---|---|
| Estructura de la Wiki | Comparación directa con el enunciado del reto (secciones requeridas) | Sí, con ajustes menores |
| Lista de cambios necesarios del Ch1 al Ch2 | Verificación contra los requisitos técnicos del enunciado punto a punto | Sí |
| Código base para FreeRTOS Task | Compilación en Arduino IDE + prueba en hardware real | Sí, con ajuste del mutex |
| Protocolo de trama PMS5003 | Comparación con el datasheet oficial de Plantower (PMS5003 Series) | Sí, coincide |
| Umbrales de calidad del aire | Verificación contra OMS 2021 Guidelines y Resolución 2254/2017 del MADS Colombia | Sí |
| Código del servidor WebServer.h | Prueba funcional en ESP32 con PC en la misma WLAN | Sí, con ajuste de `sendContent()` |

### Proceso de validación general

1. **Comparación con fuentes primarias:** toda información técnica generada por IA fue contrastada con datasheets de fabricantes, documentación oficial de librerías (Adafruit, Arduino-ESP32) o normativa oficial (OMS, MADS Colombia).
2. **Prueba en hardware:** todo código generado con asistencia de IA fue compilado, cargado al ESP32 y probado físicamente antes de considerarse válido.
3. **Revisión por el equipo:** los tres integrantes revisaron el contenido de la Wiki antes de publicarlo, corrigiendo imprecisiones y agregando los datos reales de las pruebas.

---

## 4. Declaración de uso responsable

El equipo utilizó las herramientas de IA como asistente de diseño y redacción, no como reemplazo del proceso de aprendizaje. El código final, los resultados de las pruebas, el análisis y las conclusiones son producto del trabajo del equipo. Las respuestas de IA fueron siempre revisadas, validadas y ajustadas antes de su uso.
