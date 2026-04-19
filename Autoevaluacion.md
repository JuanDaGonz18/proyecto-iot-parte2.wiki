# Autoevaluación del protocolo de pruebas

---

## 1. Evaluación general

El protocolo de pruebas diseñado cubrió los cuatro aspectos críticos del sistema: arranque y detección de sensores, lectura y visualización de variables, lógica de alertas y conectividad del tablero de control. A continuación se presenta una evaluación crítica de cada escenario, identificando fortalezas, debilidades y lecciones aprendidas.

---

## 2. Evaluación por escenario

### Escenario 1 — Arranque y detección de sensores

**Fortalezas:**
- La prueba de arranque sin BME280 demostró que el mecanismo de bloqueo funciona correctamente, garantizando que el sistema no opera con datos de temperatura/presión indefinidos.
- El mensaje de error en pantalla OLED da retroalimentación inmediata al operador sin necesidad de monitor serial.

**Debilidades:**
- No se probó el comportamiento ante desconexión del BME280 *durante* la operación (hot-unplug). Se identificó que el sistema no maneja este caso: continúa operando con el último valor válido pero no lo notifica visualmente.
- No se realizaron pruebas de arranque repetido (power cycling) más de 5 veces seguidas para verificar estabilidad a largo plazo.

**Lección aprendida:** La detección de fallos en hardware debería evaluarse también en condiciones dinámicas (fallo durante operación), no solo al arranque.

---

### Escenario 2 — Lectura de variables y visualización OLED

**Fortalezas:**
- La comparación con un termómetro de referencia permitió verificar que el DHT22 entrega valores coherentes dentro de su precisión especificada (±0.5 °C, ±2–5 % HR).
- La validación de rango implementada en software rechazó correctamente los valores `NaN` que el DHT22 devuelve cuando la lectura falla, conservando el último valor válido sin interrumpir la operación.
- El BMP280 entregó valores de presión estables y coherentes con la altitud del campus (~748 hPa a 2 560 m s.n.m.).

**Debilidades:**
- No se dispuso de un equipo de referencia certificado para validar el PM2.5. La validación del PMS5003 fue únicamente cualitativa.
- El MQ-135 no fue calibrado con gas de referencia; los valores en ppm son una aproximación no verificada.
- Las pruebas de lectura se realizaron durante períodos cortos (5–10 min). No se evaluó la deriva del sensor a largo plazo.

**Reto de hardware documentado:** durante el desarrollo se presentaron dos fallas consecutivas con el BME280. El 14 de abril el proveedor entregó un BMP280 en lugar del BME280 (módulos físicamente idénticos, error no detectable hasta intentar leer la humedad). El 16 de abril se integró un BME280 correcto adquirido por internet, que funcionó inicialmente pero dejó de responder en el bus I2C durante las pruebas posteriores. El 18 de abril se adoptó la solución definitiva: DHT22 para temperatura y humedad, más el BMP280 disponible para presión. Esta secuencia de decisiones está registrada en las [Actas de reunión](Actas).

**Lección aprendida:** Para un sistema de monitoreo ambiental real, la validación de sensores requiere equipos de referencia certificados y sesiones prolongadas. Adicionalmente, es recomendable tener sensores de respaldo disponibles desde el inicio del proyecto para no depender de una única unidad.

---

### Escenario 3 — Sistema de alertas y lógica de fusión

**Fortalezas:**
- Los cuatro niveles de calidad del aire fueron verificados manualmente con estímulos controlados (marcador permanente, humo de papel).
- El patrón de buzzer diferenciado entre nivel MALA (beep breve) y MUY MALA (doble beep) fue perceptible y distinguible en las pruebas.

**Debilidades:**
- La prueba del nivel MALA dependió de la combinación gas+PM2.5, que en condiciones reales de interior es difícil de reproducir de forma controlada sin equipos de generación de aerosoles.
- La lógica de fusión no fue evaluada con datos históricos reales de contaminación (e.g., datos de la red SIATA o de la IDEAM) para verificar si los umbrales propuestos son representativos del contexto local de Chía.
- No se probó el comportamiento del sistema cuando múltiples condiciones desfavorables se activan simultáneamente de forma sostenida (> 10 min en nivel MUY MALA).

**Lección aprendida:** La validación de la lógica de fusión requeriría un conjunto de datos etiquetados (ground truth) de calidad del aire en el campus, lo cual es trabajo futuro identificado.

---

### Escenario 4 — Tablero de control y conectividad WiFi

**Fortalezas:**
- El tablero de control funcionó correctamente en PC y smartphone durante las pruebas, sin necesidad de instalar ninguna aplicación adicional.
- El botón de desactivación de alarma respondió en menos de 1 segundo desde el clic hasta el silencio del buzzer, lo cual es aceptable para el caso de uso.
- La restricción de acceso por red local funcionó correctamente: un dispositivo con datos móviles no pudo acceder al dashboard.

**Debilidades:**
- El auto-refresh de 3 segundos genera una petición HTTP cada 3 segundos indefinidamente. En una sesión larga, esto podría afectar la estabilidad del WiFi del ESP32 (no fue evaluado a largo plazo, > 1 hora).
- No se realizaron pruebas de concurrencia: qué ocurre si dos clientes acceden al dashboard simultáneamente. El servidor web de la librería `WebServer.h` de Arduino es de un solo hilo y podría ser lento bajo carga concurrente.
- El tablero no incluye autenticación (usuario/contraseña). Cualquier dispositivo en la WLAN puede acceder sin restricción adicional.

**Lección aprendida:** Para un despliegue real, el servidor web debería evaluarse bajo carga y se debería implementar al menos autenticación HTTP básica.

---

## 3. Limitaciones globales identificadas

| Limitación | Impacto | Mitigación aplicada | Trabajo futuro |
|---|---|---|---|
| MQ-135 sin calibración real | Los valores de gas en ppm son aproximados | Escala documentada como "demo" | Calibración con gas de referencia (NO₂ o CO₂) |
| Sin validación cruzada del PM2.5 | No se puede comparar con estación oficial | Validación cualitativa con fuentes de humo | Colocación junto a monitor certificado |
| Servidor web de un solo hilo | Posible lentitud con múltiples clientes | Pruebas con un solo cliente a la vez | Migración a AsyncWebServer |
| Sin autenticación HTTP | Cualquier dispositivo en la WLAN puede acceder | Restricción por red local (inherente) | Implementar HTTP Basic Auth |
| Sin persistencia de datos | El histórico se pierde al reiniciar el ESP32 | 30 lecturas en RAM (suficiente para demo) | Almacenamiento en SPIFFS o tarjeta SD |
| Dos sensores en lugar de uno para meteorología | DHT22 + BMP280 en lugar del BME280 original | Mismas 3 variables cubiertas; documentado en actas | Reemplazar por un BME280 de proveedor confiable |
| Deriva del DHT22 por temperatura | La lectura puede variar ligeramente con cambios bruscos | Validación de rango con `isnan` | Promediado de las últimas N lecturas |

---

## 4. Calificación del equipo al protocolo de pruebas

| Aspecto | Calificación (1–5) | Justificación |
|---|---|---|
| Cobertura de escenarios | 4 | Se cubrieron los cuatro flujos principales del sistema |
| Reproducibilidad | 3 | Algunos escenarios dependen de estímulos manuales no controlados |
| Comparación con referencia | 2 | Solo temperatura/humedad con referencia; PM2.5 y gas sin referencia certificada |
| Documentación de resultados | 4 | Resultados tabulados con columnas esperado/obtenido |
| Identificación de limitaciones | 5 | Todas las limitaciones conocidas fueron documentadas explícitamente |
