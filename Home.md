# Sistema IoT de Monitoreo de Calidad del Aire — Sabana Centro

> **Challenge #2 — Internet de las Cosas 2026-1**  
> Facultad de Ingeniería · Universidad de la Sabana

---

## Resumen general

Este proyecto presenta el diseño, desarrollo e implementación de un prototipo funcional de sistema IoT de bajo costo para el monitoreo continuo de la calidad del aire en el campus de la Universidad de la Sabana, ubicado en el municipio de Chía, Cundinamarca, zona perteneciente a la región Sabana Centro.

El sistema integra múltiples sensores ambientales —material particulado fino (PM2.5), gases contaminantes y variables meteorológicas— con un microcontrolador ESP32 que actúa simultáneamente como nodo de adquisición, procesador de señales y servidor web embebido. Las autoridades del campus pueden acceder a un **tablero de control** desde cualquier dispositivo conectado a la red Wi-Fi local, sin necesidad de Internet ni infraestructura en la nube.

---

## Motivación y justificación

La calidad del aire en Colombia representa una amenaza creciente para la salud pública. Estimaciones recientes indican que entre 15 000 y 20 000 muertes anuales en el país podrían estar asociadas a la exposición prolongada a contaminantes atmosféricos [1]. Un estudio de la CAR reveló que la actividad industrial es responsable de más del 50 % de las partículas PM10 en la región Sabana Centro–Bogotá, en concentraciones que superan los umbrales de riesgo establecidos [2]. La exposición prolongada a estos contaminantes representa una amenaza directa, especialmente para poblaciones vulnerables [3].

El campus de la Universidad de la Sabana, ubicado en Chía, se encuentra dentro de esta zona de influencia. A pesar de ello, no cuenta con un sistema de monitoreo continuo y accesible para su comunidad. Este vacío tecnológico justifica la implementación de un sistema IoT distribuido y de bajo costo que permita:

- Detectar en tiempo real picos de contaminación en el microclima del campus.
- Alertar a la comunidad universitaria y a las autoridades de forma inmediata, tanto *in situ* como a través de un tablero de control local.
- Complementar las estaciones de monitoreo oficiales, que no siempre detectan variaciones locales en microclimas urbanos.

---

## Pregunta guía

> ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real la concentración de material particulado (PM2.5), gases contaminantes y variables meteorológicas en el campus de la Universidad de la Sabana (Chía, Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas, y emita alertas tempranas *in situ* y en un tablero de control local a las autoridades de manera efectiva?

---

## Equipo de trabajo

| Integrante | Rol principal |
|------------|--------------|
| Juan David González | Investigación, estructura base y creación de la Wiki, cableado y montaje final del prototipo |
| Jorge Luis Alarcón | Investigación, desarrollo del firmware (WiFi, servidor web, dashboard), cableado y montaje final del prototipo |
| Jaime Andrés Olarte | Diagramas UML y de bloques, revisión y edición de la Wiki, producción y edición del video demostrativo |

---

## Estructura de la documentación

| Página | Contenido |
|--------|----------|
| **Home** | Resumen, motivación, equipo y estructura *(esta página)* |
| **Solución propuesta** | Restricciones de diseño, arquitectura, UML, esquemático |
| **Desarrollo por módulos** | Descripción técnica de cada módulo software y hardware |
| **Configuración experimental y resultados** | Protocolo de pruebas, mediciones y análisis |
| **Autoevaluación del protocolo de pruebas** | Evaluación crítica de la metodología aplicada |
| **Conclusiones y trabajo futuro** | Retos, limitaciones, próximos pasos |
| **Uso de Inteligencia Artificial** | Herramientas consultadas, prompts y validación |
| **Anexos** | Código fuente documentado, esquemáticos y material complementario |

---

## Referencias

[1] Infobae Colombia, "Crisis ambiental con consecuencias mortales: la contaminación del aire ya cobra miles de vidas en Colombia," *Infobae*, jun. 25, 2025. [En línea]. Disponible en: https://www.infobae.com/colombia/2025/06/25/crisis-ambiental-con-consecuencias-mortales-la-contaminacion-del-aire-ya-cobra-miles-de-vidas-en-colombia/. [Accedido: 6-abr-2026].

[2] Redacción Medio Ambiente, "Detectan metales peligrosos en el aire de la sabana de Bogotá: arsénico y cromo superan umbrales," *Cambio Colombia*, oct. 25, 2025. [En línea]. Disponible en: https://cambiocolombia.com/medio-ambiente/articulo/2025/10/detectan-metales-peligrosos-en-el-aire-de-la-sabana-de-bogota. [Accedido: 6-abr-2026].

[3] Greenpeace Colombia, "La calidad del aire en Colombia sigue siendo una amenaza para la salud pública," *Greenpeace*, mar. 15, 2025. [En línea]. Disponible en: https://www.greenpeace.org/colombia/noticia/campanas/contaminacion/la-calidad-del-aire-en-colombia-sigue-siendo-una-amenaza-para-la-salud-publica/. [Accedido: 6-abr-2026].