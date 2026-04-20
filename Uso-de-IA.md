# Uso de Inteligencia Artificial

> Esta sección documenta de manera transparente el uso de herramientas de Inteligencia Artificial durante el desarrollo del Challenge #2, cumpliendo con los requisitos del enunciado del proyecto.

---

## 1. Herramientas utilizadas

| Herramienta        | Proveedor  | Uso principal |
|-------------------|-----------|--------------|
| Claude Sonnet 4.5 / 4.6 | Anthropic | Diagnóstico técnico, generación de código, redacción de documentación, apoyo en diseño de arquitectura y troubleshooting |

---

## 2. Asistencia técnica durante el desarrollo

### 2.1 Contexto

Durante la fase de integración del sistema (19 de abril de 2026), se utilizó asistencia de IA como apoyo para el diagnóstico de fallos en hardware y validación del sistema embebido basado en ESP32.

---

### 2.2 Problemáticas abordadas

Mediante el uso de IA se logró:

1. Detección y prueba individual de sensores  
2. Diagnóstico de comunicación I2C  
3. Identificación de cortocircuito entre SDA y GND  
4. Implementación de un sistema de respaldo con sensor DHT  

---

### 2.3 Resultados obtenidos

- Generación de múltiples códigos de prueba para sensores (.ino)  
- Desarrollo de scripts de diagnóstico para bus I2C  
- Elaboración de guías de troubleshooting paso a paso  
- Implementación de una solución robusta con redundancia de sensores  

---

### 2.4 Evidencia de uso (conversaciones)

- **Juan David González:**  
  https://claude.ai/share/841fcf54-1ad7-47aa-a5ab-12b9a91ff363  

- **Jorge Luis Alarcón:**  
  https://claude.ai/share/39aab560-3256-4e9f-b5f0-cc6fa03f3893  

---

### 2.5 Impacto en el proyecto

El uso de asistencia de IA permitió:

1. Reducir el tiempo de diagnóstico de fallos de más de 4 horas a aproximadamente 1 hora  
2. Identificar errores críticos de hardware mediante análisis sistemático  
3. Generar más de 15 archivos técnicos entre código y documentación  
4. Mejorar la robustez del sistema mediante implementación de redundancias  

---

## 3. Proceso de validación

Para garantizar la calidad y veracidad de la información generada con IA, se siguió el siguiente proceso:

1. **Comparación con fuentes primarias:**  
   Toda la información técnica fue contrastada con datasheets de fabricantes (Plantower, Bosch, Espressif), documentación oficial de librerías (Adafruit, Arduino-ESP32, ArduinoJson) y normativa vigente.

2. **Prueba en hardware:**  
   Todo el código generado fue compilado, cargado en el ESP32 y validado mediante pruebas físicas reales.  
   El código final (`monitor_cLI.ino`) fue modificado y adaptado por el equipo.

3. **Revisión del equipo:**  
   Los integrantes revisaron y ajustaron toda la documentación antes de su publicación, asegurando coherencia, precisión técnica y adecuación al contexto académico.

---

## 4. Declaración de uso responsable

El equipo utilizó herramientas de Inteligencia Artificial como apoyo en tareas de:

- Diagnóstico técnico  
- Generación de código base  
- Redacción de documentación  

Sin embargo:

- La IA **no reemplazó el proceso de aprendizaje ni el desarrollo técnico del equipo**  
- Todas las decisiones de diseño fueron tomadas y validadas por los integrantes  
- El código final fue probado, modificado y comprendido completamente por el equipo  
- Todas las salidas generadas por IA fueron verificadas antes de su uso  

---

## 5. Conclusión

La integración de herramientas de Inteligencia Artificial permitió optimizar el proceso de desarrollo, especialmente en etapas críticas como el diagnóstico de fallos y la validación del sistema. Su uso responsable contribuyó a mejorar la eficiencia del equipo sin comprometer la rigurosidad técnica ni el aprendizaje del proyecto.