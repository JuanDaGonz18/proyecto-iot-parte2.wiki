# Cambios Ch3 — Análisis completo respecto al Ch2

## Resumen ejecutivo

El Challenge #3 **no reemplaza** el Ch2: lo extiende. Todo lo construido (ESP32, sensores, OLED, LEDs, buzzer, FreeRTOS, servidor web embebido, histórico en SPIFFS) se reutiliza intacto. Lo que agrega el Ch3 son **4 capas nuevas** por encima: un gateway en Raspberry Pi, un broker MQTT local, almacenamiento en SQLite, visualización global en Ubidots y un módulo de IA con API externa.

---

## Tabla comparativa Ch2 vs Ch3

| Componente | Ch2 | Ch3 |
|---|---|---|
| ESP32 + sensores + OLED + LEDs + buzzer | ✅ | ✅ reutilizado |
| Servidor web embebido (tablero local) | ✅ | ✅ se mantiene |
| FreeRTOS (tareas, cores, prioridades) | ✅ | ✅ se mantiene |
| Dashboard con histórico SPIFFS | ✅ | ✅ se mantiene |
| Publicación MQTT desde el ESP32 | ❌ | 🆕 agregado |
| Raspberry Pi como Gateway IoT | ❌ | 🆕 agregado |
| Mosquitto (broker MQTT local en RPi) | ❌ | 🆕 agregado |
| Script Python: MQTT → SQLite → Ubidots | ❌ | 🆕 agregado |
| SQLite en la RPi | ❌ | 🆕 agregado |
| Ubidots (plataforma IoT en la nube) | ❌ | 🆕 agregado |
| Módulo de IA (Gemini / ChatGPT API) | ❌ | 🆕 agregado |
| Modelo de negocio en la Wiki | ❌ | 🆕 agregado |
| Acceso al dashboard desde cualquier lugar | ❌ | 🆕 vía Ubidots |

---

## Arquitectura completa Ch3

```text
[Sensores]
   │
[ESP32] ──── WiFi AP (tablero local) ──── Navegador en WLAN local
   │
MQTT puerto 1883
   │
[Raspberry Pi — Gateway IoT]
 ├── Mosquitto (broker MQTT local)
 ├── SQLite (base de datos local)
 ├── Script Python (suscriptor MQTT → SQLite → Ubidots)
 └── Módulo IA (API Gemini/ChatGPT → predicción / recomendación)
   │
MQTT sobre Internet (broker Ubidots)
   │
[Ubidots — plataforma IoT en la nube]
 └── Dashboard global (accesible desde cualquier parte de Colombia)
```
---

## Cambios por integrante

### Juan David — ESP32

| Qué había en Ch2 | Qué cambia en Ch3 |
|---|---|
| ESP32 en modo AP (Access Point) | Cambiar a modo **cliente WiFi** para conectarse al router |
| Datos solo en el servidor web embebido | Agregar publicación MQTT cada 2 s al topic correspondiente |
| Librería `WiFi.h` y `WebServer.h` | Agregar **PubSubClient** como cliente MQTT |
| Tablero local funcionando | Mantenerlo operativo **en paralelo** con el nuevo flujo MQTT |

**Cambios en el código Arduino:**
- Cambiar `WiFi.softAP(...)` por `WiFi.begin(ssid, password)`
- Instalar e importar `PubSubClient`
- Definir IP del broker (Raspberry Pi) y puerto 1883
- Implementar función `reconnect()` para reconexión automática
- En el loop: publicar JSON con los datos del sensor al topic MQTT

---

### Jorge — Raspberry Pi

Todo lo de esta capa es **100% nuevo** respecto al Ch2.

**Instalaciones requeridas:**
```bash
sudo apt install mosquitto mosquitto-clients
pip install paho-mqtt
# sqlite3 ya viene incluido en Python
```

**Lo que hay que construir:**

1. **Broker Mosquitto** — configurar y verificar que recibe los mensajes del ESP32
2. **Script Python suscriptor** — flujo completo:
suscribirse al topic MQTT
→ recibir mensaje JSON
→ guardar en tabla SQLite (timestamp real, valor, unidad)
→ reenviar a Ubidots vía HTTP o MQTT

3. **Módulo de IA** — consumir API de Gemini (Google AI Studio, gratuita) o ChatGPT:
   - Enviar el estado actual del sistema como prompt
   - Recibir recomendación o predicción
   - Mostrarla en Ubidots o en el tablero local

---

### Jaime — Documentación y Wiki

| Ítem | Ch2 | Ch3 |
|---|---|---|
| Wiki general del proyecto | ✅ | Actualizar con toda la nueva arquitectura |
| Diagrama de bloques | Solo ESP32 + sensores | Agregar RPi, MQTT, SQLite, Ubidots, IA |
| UML de secuencia | Flujo local | Agregar secuencia con MQTT broker → RPi → Ubidots |
| UML de estados / componentes | Básico Ch2 | Actualizar con nuevos componentes |
| Modelo de negocio | ❌ no existía | 🆕 redactar borrador completo |
| Resultados y autoevaluación | Ch2 | Sección nueva para Ch3 |
| Actas de reunión | Solo Jaime en acta 1 | **Jaime en las 3 actas**, participación explícita |

---

## Los 6 errores del Ch2 que deben corregirse en Ch3

El profesor los señaló explícitamente. No son opcionales.

| # | Error Ch2 | Corrección obligatoria Ch3 |
|---|---|---|
| 1 | Esquemático no subido a la Wiki | Subir PNG/Fritzing a los Anexos con link directo visible |
| 2 | Login no mostrado en el pitch | Mostrar el formulario de login durante la sustentación y explicarlo |
| 3 | Jaime sin cámara en el video | Jaime **con cámara encendida** obligatoriamente en el video |
| 4 | FreeRTOS sin justificación | Documentar en la Wiki: por qué prioridad 2, por qué Core 0 vs Core 1, por qué no se usó mutex |
| 5 | Timestamp sin hora real | El histórico debe mostrar **hora real** (RTC o NTP), no segundos desde arranque |
| 6 | Actas sin los tres | Jaime debe aparecer en las **3 actas** de reunión |

---

## Criterios para llegar a EXPERTO en la rúbrica Ch3

### Ítem 1 — Diseño (60%)

- [ ] Todas las etapas del ecosistema IoT funcionando: sensado → MQTT → Gateway → SQLite → Ubidots → IA
- [ ] Esquemático del hardware visible en la Wiki (PNG o Fritzing)
- [ ] Diagrama de bloques actualizado con la RPi y el flujo completo
- [ ] UML actualizados: secuencia (incluye MQTT), estados, componentes
- [ ] Modelo de negocio redactado y publicado en la Wiki
- [ ] Elemento innovador demostrable — el módulo de IA bien implementado puede cubrir este punto

### Ítem 2 — Comunicación (30%)

- [ ] Video con los **tres integrantes en cámara**
- [ ] Pitch con demo en vivo: flujo ESP32 → MQTT → Ubidots visible en pantalla en tiempo real
- [ ] Capacidad de responder preguntas sobre MQTT, SQLite, Ubidots y el módulo de IA

### Ítem 3 — Autoaprendizaje (10%)

- [ ] Actas de reunión con los **tres integrantes** en cada una
- [ ] Evidencia de que MQTT, SQLite y la API de IA se aprendieron durante el reto (no eran conocidos del Ch2)

---

## Checklist de entrega final

- [ ] Código ESP32 actualizado con PubSubClient y publicación MQTT
- [ ] Broker Mosquitto funcionando en la RPi
- [ ] Script Python: MQTT → SQLite → Ubidots operativo
- [ ] Módulo de IA integrado con respuesta visible
- [ ] Dashboard de Ubidots accesible y mostrando datos en tiempo real
- [ ] Wiki actualizada: arquitectura, diagramas, UML, modelo de negocio, resultados, autoevaluación
- [ ] Esquemático en Anexos de la Wiki
- [ ] FreeRTOS justificado en la Wiki
- [ ] Timestamp con hora real en el histórico
- [ ] Video grabado con los tres en cámara
- [ ] 3 actas de reunión con los tres integrantes
- [ ] Todo subido a GitHub y Teams