# Configuración experimental, resultados y análisis

---

## 1. Configuración experimental

### Entorno de prueba

Las pruebas se realizaron en el campus de la Universidad de la Sabana, Chía, Cundinamarca (altitud aproximada: 2 560 m s.n.m.). El prototipo se ubicó en un punto fijo interior con ventilación natural para capturar variaciones reales del ambiente.

| Parámetro | Detalle |
|---|---|
| Ubicación | Campus Universidad de la Sabana, Chía |
| Altitud aproximada | 2 560 m s.n.m. |
| Condición del entorno | Interior con ventilación natural |
| Red WiFi utilizada | WLAN del laboratorio de Ingeniería |
| Dispositivos de acceso al dashboard | PC con Chrome / smartphone Android |
| Duración de cada prueba | 10–15 minutos por escenario |

### Herramientas de validación

- **Monitor serial (115200 baud):** para verificar los valores en tiempo real durante el desarrollo.
- **Simulación Wokwi:** validación de la lógica de software antes del montaje físico (ver **[Anexos](Anexos)**).
- **Navegador web:** acceso al tablero de control desde PC y smartphone en la misma WLAN.
- **Multímetro:** verificación de niveles de voltaje en pines del ESP32.

---

## 2. Protocolo de pruebas

Se definieron cuatro escenarios de prueba, cada uno orientado a validar un aspecto específico del sistema.

### Escenario 1 — Arranque y detección de sensores

**Objetivo:** Verificar que el sistema detecte todos los sensores al encender y no arranque si el BME280 no responde.

**Procedimiento:**
1. Encender el ESP32 con todos los sensores conectados.
2. Observar la secuencia de mensajes en el monitor serial y en el OLED.
3. Desconectar el BME280 y repetir el encendido.

**Resultado esperado:**
- Con todos los sensores: el sistema muestra "Sistema IoT — Listo." en el OLED y empieza a tomar lecturas.
- Sin BME280: el sistema permanece en bucle mostrando "ERROR SENSOR — No se detecta BME/BMP280 — Reintentando..." hasta que el sensor se conecte.

**Resultado obtenido:** ✅ Conforme al esperado.

---

### Escenario 2 — Lectura de variables y visualización OLED

**Objetivo:** Verificar que los valores leídos por cada sensor son coherentes con el ambiente real.

**Procedimiento:**
1. Dejar el sistema activo durante 5 minutos en condiciones de interior normal.
2. Registrar los valores mostrados en el OLED y en el monitor serial cada 30 segundos.
3. Comparar temperatura y humedad con un termómetro/higrómetro de referencia disponible en el laboratorio.

**Resultados obtenidos:**

| Variable | Valor esperado (referencia) | Valor medido | Diferencia |
|---|---|---|---|
| Temperatura | ~18 °C | [Completar con datos reales] | [Completar] |
| Humedad | ~70 % | [Completar con datos reales] | [Completar] |
| Presión | ~748 hPa | [Completar con datos reales] | [Completar] |
| PM2.5 | < 15 µg/m³ (interior) | [Completar con datos reales] | [Completar] |

> **Nota:** Completar con los valores medidos durante las pruebas físicas antes de la sustentación.

---

### Escenario 3 — Sistema de alertas y lógica de fusión

**Objetivo:** Verificar que el sistema clasifica correctamente la calidad del aire y activa los actuadores correspondientes.

**Procedimiento:**
1. **Nivel BUENA:** dejar el sistema en condiciones normales de interior. Verificar LED verde encendido.
2. **Nivel MODERADA/MALA:** acercar un marcador permanente o encendedor al MQ-135 para elevar la lectura de gas. Verificar cambio de LED y buzzer.
3. **Nivel MUY MALA:** simular PM2.5 alto cubriendo momentáneamente el PMS5003 con humo de papel quemado. Verificar alarma continua.

**Resultados obtenidos:**

| Escenario | LED esperado | Buzzer esperado | Resultado |
|---|---|---|---|
| Condición normal | Verde | Apagado | ✅ / ❌ [Completar] |
| Gas moderado | Amarillo | Apagado | ✅ / ❌ [Completar] |
| Gas alto | Rojo | Beep breve | ✅ / ❌ [Completar] |
| PM2.5 crítico | Rojo | Alarma continua | ✅ / ❌ [Completar] |

---

### Escenario 4 — Tablero de control y conectividad WiFi

**Objetivo:** Verificar el funcionamiento completo del servidor web embebido, el dashboard, el histórico y el botón de desactivación de alarma.

**Procedimiento:**
1. Conectar PC y smartphone a la misma WLAN que el ESP32.
2. Ingresar la IP del ESP32 en el navegador (e.g., `http://192.168.X.X`).
3. Verificar que cargue el tablero de control con los valores actuales.
4. Esperar 30 segundos y verificar que el histórico se actualiza.
5. Provocar una alarma (escenario 3) y desactivarla desde el botón del dashboard.
6. Intentar acceder al dashboard desde un dispositivo conectado a otra red (hotspot). Verificar que no es accesible.

**Resultados obtenidos:**

| Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|
| Dashboard carga en PC (WLAN) | Página HTML con valores | ✅ / ❌ [Completar] |
| Dashboard carga en smartphone (WLAN) | Página HTML con valores | ✅ / ❌ [Completar] |
| Auto-refresh cada 3 s | Valores se actualizan solos | ✅ / ❌ [Completar] |
| Histórico 30 lecturas | Tabla con timestamps | ✅ / ❌ [Completar] |
| Botón "Apagar alarma" | Buzzer se silencia | ✅ / ❌ [Completar] |
| Acceso desde otra red | No accesible | ✅ / ❌ [Completar] |

---

## 3. Análisis de resultados


