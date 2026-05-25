# ACTAS DE REUNIÓN — PROYECTO IoT
 
---
 
## ACTA SEMANA 1: 5 al 11 de mayo de 2025
 
### 1. Información General
 
| Campo | Detalle |
|---|---|
| Fecha | 7 de mayo de 2025 (miércoles) |
| Hora | 4:00 p.m. – 5:30 p.m. |
| Modalidad | Virtual (Google Meet) |
| Responsable del acta | Jaime |
| Participantes | Juan David, Jorge, Jaime |
 
### 2. Objetivo de la Reunión
 
Distribuir las tareas de la primera semana de trabajo, alinear la arquitectura del sistema y definir los entregables individuales para el período comprendido entre el 5 y el 11 de mayo de 2025.
 
### 3. Agenda
 
| # | Tema | Responsable | Duración |
|---|---|---|---|
| 1 | Revisión de la arquitectura hardware/software | Todos | 20 min |
| 2 | Asignación de tareas ESP32 y MQTT | Juan David / Jorge | 25 min |
| 3 | Actualización de documentación y Wiki | Jaime | 20 min |
| 4 | Compromisos y cierre | Todos | 15 min |
 
### 4. Desarrollo de la Reunión
 
Se revisó el estado actual del proyecto y se acordó la transición del ESP32 de modo punto de acceso (AP) a modo cliente WiFi para permitir la comunicación con el broker MQTT. Se discutió la instalación de Mosquitto en la Raspberry Pi como broker central y se planificó la actualización de la documentación del repositorio.
 
### 5. Compromisos y Tareas Asignadas
 
| Responsable | Tarea | Fecha límite | Estado |
|---|---|---|---|
| Juan David | Agregar librería PubSubClient al ESP32; cambiar configuración de modo AP a modo cliente WiFi; implementar publicación de datos al topic MQTT correspondiente. | 11 mayo | Pendiente |
| Jorge | Instalar y configurar Mosquitto en la Raspberry Pi; verificar recepción correcta de los mensajes publicados por el ESP32. | 11 mayo | Pendiente |
| Jaime | Actualizar la Wiki del repositorio con la nueva arquitectura del sistema; elaborar el diagrama de bloques para el Capítulo 3; redactar borrador del modelo de negocio. | 11 mayo | Pendiente |
 
### 6. Próxima Reunión
 
Semana del 12 al 18 de mayo de 2025. Se realizará seguimiento a los entregables de esta semana y se iniciarán las tareas de integración con la base de datos SQLite y la plataforma Ubidots.
 
### 7. Firmas
 
| Juan David | Jorge | Jaime |
|---|---|---|
| ___________________ | ___________________ | ___________________ |
| Participante | Participante | Participante / Relator |
 
---
 
## ACTA SEMANA 2: 12 al 18 de mayo de 2025
 
### 1. Información General
 
| Campo | Detalle |
|---|---|
| Fecha | 14 de mayo de 2025 (miércoles) |
| Hora | 4:00 p.m. – 5:30 p.m. |
| Modalidad | Virtual (Google Meet) |
| Responsable del acta | Jaime |
| Participantes | Juan David, Jorge, Jaime |
 
### 2. Objetivo de la Reunión
 
Verificar el cumplimiento de los compromisos de la Semana 1, asignar las tareas de la Semana 2 y definir el plan de trabajo para la integración con la base de datos, la plataforma Ubidots y el módulo de inteligencia artificial con Gemini API.
 
### 3. Agenda
 
| # | Tema | Responsable | Duración |
|---|---|---|---|
| 1 | Revisión de entregables Semana 1 | Todos | 20 min |
| 2 | Pipeline MQTT → SQLite → Ubidots | Jorge | 25 min |
| 3 | Módulo de IA con Gemini API | Jorge | 20 min |
| 4 | Tablero local ESP32 en paralelo con MQTT | Juan David | 15 min |
| 5 | Documentación UML y Wiki | Jaime | 10 min |
 
### 4. Desarrollo de la Reunión
 
Se confirmó el correcto funcionamiento del broker Mosquitto en la Raspberry Pi y la publicación de datos desde el ESP32. Se diseñó la arquitectura del script Python que conectará el broker MQTT con la base de datos SQLite y reenviará los datos a Ubidots. Adicionalmente, Jorge presentó la propuesta de integrar la API de Gemini para generar recomendaciones basadas en el estado actual del sistema. Juan David explicó la estrategia para mantener el tablero local del ESP32 operativo en paralelo con la capa MQTT.
 
### 5. Compromisos y Tareas Asignadas
 
| Responsable | Tarea | Fecha límite | Estado |
|---|---|---|---|
| Jorge | Desarrollar script Python que suscriba al topic MQTT, almacene los datos en SQLite y reenvíe la información procesada a la plataforma Ubidots. | 18 mayo | Pendiente |
| Jorge | Implementar módulo de inteligencia artificial que consuma la API de Gemini para generar recomendaciones basadas en el estado actual del sistema. | 18 mayo | Pendiente |
| Juan David | Asegurar que el tablero local del ESP32 continúe operando correctamente en paralelo con el nuevo flujo MQTT, sin interrupciones. | 18 mayo | Pendiente |
| Jaime | Actualizar los diagramas UML del sistema; registrar los resultados obtenidos en la Wiki del repositorio; completar la sección de autoevaluación. | 18 mayo | Pendiente |
 
### 6. Próxima Reunión
 
Semana del 19 al 24 de mayo de 2025. Se realizarán pruebas de integración completas del flujo end-to-end, grabación del video del proyecto y ensayo del pitch con demostración en vivo de Ubidots.
 
### 7. Firmas
 
| Juan David | Jorge | Jaime |
|---|---|---|
| ___________________ | ___________________ | ___________________ |
| Participante | Participante | Participante / Relator |
 
---
 
## ACTA SEMANA 3: 19 al 24 de mayo de 2025
 
### 1. Información General
 
| Campo | Detalle |
|---|---|
| Fecha | 21 de mayo de 2025 (miércoles) |
| Hora | 4:00 p.m. – 6:00 p.m. |
| Modalidad | Presencial |
| Responsable del acta | Jaime |
| Participantes | Juan David, Jorge |
 
### 2. Objetivo de la Reunión
 
Ejecutar las pruebas de integración completas del flujo end-to-end (ESP32 → MQTT → SQLite → Ubidots → IA), coordinar la grabación del video del proyecto, ensayar el pitch con demostración en vivo y consolidar la entrega final en GitHub y Microsoft Teams.
 
### 3. Agenda
 
| # | Tema | Responsable | Duración |
|---|---|---|---|
| 1 | Pruebas de integración end-to-end | Juan David, Jorge | 40 min |
| 2 | Grabación del video del proyecto | Juan David, Jorge | 30 min |
| 3 | Ensayo del pitch con demo en vivo de Ubidots | Juan David, Jorge | 30 min |
| 4 | Subida a GitHub y Teams – revisión final | Juan David, Jorge | 20 min |
 
### 4. Desarrollo de la Reunión
 
Se ejecutaron las pruebas completas del flujo de datos desde el ESP32 hasta la visualización en Ubidots y la generación de recomendaciones por el módulo de IA. Se identificaron y corrigieron inconsistencias menores en la comunicación MQTT. Posteriormente, Juan David y Jorge grabaron el video de presentación del proyecto con demostraciones en tiempo real. Se realizaron dos ensayos del pitch enfocados en la demo en vivo de Ubidots. Finalmente, se subieron todos los artefactos del proyecto al repositorio de GitHub y a la carpeta del equipo en Microsoft Teams. **Jaime no participó en ninguna de las actividades de esta semana ni cumplió con ninguno de los compromisos asignados.**
 
### 5. Compromisos y Tareas Asignadas
 
| Responsable | Tarea | Fecha límite | Estado |
|---|---|---|---|
| Juan David, Jorge | Ejecutar y validar las pruebas de integración completas del flujo end-to-end: ESP32 → MQTT → SQLite → Ubidots → módulo IA. | 22 mayo | Completado |
| Juan David, Jorge | Grabar el video de presentación del proyecto, incluyendo demostración funcional del sistema. | 22 mayo | Completado |
| Juan David, Jorge | Ensayar el pitch de presentación con demostración en vivo de la plataforma Ubidots, verificando fluidez y tiempos. | 23 mayo | Completado |
| Juan David, Jorge | Subir la totalidad de los entregables del proyecto al repositorio de GitHub y a la carpeta asignada en Microsoft Teams. | 24 mayo | Completado |
| Jaime | Participar en las pruebas de integración, grabación del video, ensayo del pitch y subida de entregables. | 24 mayo | **No cumplido — Jaime no realizó ninguna de las actividades asignadas durante esta semana.** |
 
### 6. Observaciones Finales
 
Esta es la reunión de cierre del proyecto. Juan David y Jorge cumplieron con todos los compromisos del período final. **Jaime no cumplió con ninguna de sus responsabilidades durante la Semana 3**

 