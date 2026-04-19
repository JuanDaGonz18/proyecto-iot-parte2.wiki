# Actas de reunión

---

# ACTA DE REUNIÓN I – PROYECTO IoT

## Fecha
09 de abril de 2026

## Integrantes
- Juan David González
- Jorge Luis Alarcón
- Jaime Andrés Olarte

## Objetivo
Organizar y distribuir las tareas del proyecto del segundo corte, asegurando avances progresivos y evitando los errores del primer corte.

## Tareas definidas

### 1. Integración física (PRIORIDAD ALTA)
- Conectar todos los componentes del sistema.
- Verificar el correcto funcionamiento del hardware.
- Preparar el sistema para pruebas con el código.

**Responsables:**
- Juan David González 
- Jorge Luis Alarcón 

### 2. Cableado y montaje
- Rehacer el cableado de forma ordenada.
- Reducir errores de conexión y mejorar la presentación.
- Montar el sistema en la caja (cuando esté disponible).

**Responsables:**
- Juan David González 
- Jorge Luis Alarcón 

### 3. Código
- Revisar y mejorar el código existente.
- Implementar correctamente la lógica de fusión de datos.
- Preparar el sistema para pruebas reales.

**Responsable:**
- Jorge Luis Alarcón

### 4. Simulación
- Realizar simulación en la plataforma indicada por el profesor.
- Emular el comportamiento de Arduino, ESP32 y Raspberry Pi.
- Validar el funcionamiento del sistema de manera virtual.

**Responsable:**
- Jorge Luis Alarcón

### 5. Wiki
- Completar y mejorar la documentación existente.
- Incluir:
  - Descripción del sistema
  - Lógica de fusión de datos
  - Explicaciones técnicas claras

**Responsable:**
- Jaime Andrés Olarte

### 6. Diagramas
- Elaborar diagramas del sistema (incluyendo el solicitado por el profesor).
- Representar de forma clara la arquitectura y flujo de datos.

**Responsable:**
- Jaime Andrés Olarte

### 7. Componentes
- Conseguir el sensor faltante para el sistema.

**Responsable:**
- Jaime Andrés Olarte

### 8. Caja del proyecto
- Comprar la caja para el montaje del sistema.
- Coordinar la entrega para asegurar su recepción.

**Responsable:**
- Juan David González

### 9. Referencias y uso de IA
- Incluir referencias académicas que respalden la lógica implementada.
- Documentar los prompts utilizados en herramientas de IA.

**Responsables:**
- Todos los integrantes

## Próximos hitos
- **Antes del lunes:**
  - Conseguir el sensor (si es posible).
  - Revisar requerimientos de la simulación.
- **Martes después de las 12:**
  - Realizar el cableado.
  - Integrar componentes.
  - Ejecutar pruebas del sistema.

## Acuerdos
- Mantener comunicación constante entre los integrantes.
- Informar con anticipación cualquier inconveniente.
- Distribuir la carga de trabajo de manera equitativa.
- Evitar dejar tareas para último momento.

---

# ACTA DE REUNIÓN II – PROYECTO IoT

## Fecha
14 de abril de 2026

## Integrantes
- Juan David González
- Jorge Luis Alarcón

## Objetivo
Realizar la integración física del sistema con los componentes adquiridos y verificar el funcionamiento del hardware antes de la entrega.

## Desarrollo de la reunión

Se procedió a conectar y montar todos los componentes del sistema sobre la protoboard. Durante la sesión se identificó un problema crítico con el sensor de temperatura, humedad y presión: **el proveedor entregó un BMP280 en lugar del BME280 solicitado**. Los dos módulos son físicamente idénticos y el empaque no indicaba claramente el modelo, por lo que el error solo se detectó al intentar leer la humedad, variable que el BMP280 no mide.

El equipo decidió adaptar el sistema para operar con el BMP280 disponible, ajustando el código para omitir la lectura de humedad y marcando el valor como no disponible (`--`) en el OLED y en el dashboard. El sistema quedó funcional con temperatura y presión, pero sin humedad.

## Tareas realizadas

### 1. Montaje físico del sistema
- Conexión de PMS5003, BMP280 (reemplazando BME280), MQ-135, OLED SSD1306, LEDs y buzzer al ESP32.
- Verificación de niveles de voltaje (3.3V y 5V) en cada componente.
- Prueba del bus I2C con scanner para confirmar las direcciones de los dispositivos.

**Responsables:**
- Juan David González 
- Jorge Luis Alarcón 

### 2. Adaptación del código al BMP280
- Modificación de la función `leerBME280()` para manejar la ausencia de humedad.
- Ajuste de la visualización en OLED y dashboard para mostrar `--` en humedad.

**Responsable:**
- Jorge Luis Alarcón

## Problemas identificados
- **Sensor incorrecto:** se recibió BMP280 en lugar de BME280. Impacto: la variable de humedad no está disponible en este ciclo.
- **Dirección I2C:** el módulo BMP280 respondía en `0x76`, confirmado con scanner I2C.

## Acuerdos
- Conseguir un BME280 original por internet para recuperar la lectura de humedad antes de la entrega.
- Documentar el incidente en la Wiki como parte del registro de retos del proyecto.

---

# ACTA DE REUNIÓN III – PROYECTO IoT

## Fecha
16 de abril de 2026

## Integrantes
- Juan David González
- Jorge Luis Alarcón

## Objetivo
Decorar y cerrar el enclosure del sistema, e integrar el BME280 recién adquirido para recuperar la lectura de humedad.

## Desarrollo de la reunión

Se recibió un BME280 adquirido por internet. Se procedió a sustituir el BMP280 por el BME280 y a verificar las lecturas de temperatura, humedad y presión. El sensor fue detectado correctamente en la dirección I2C `0x76` y las tres variables se leyeron con valores coherentes.

Adicionalmente, se realizó la decoración de la caja del proyecto y el montaje definitivo del sistema dentro del enclosure. Al finalizar la sesión, el sistema quedó completamente ensamblado y operativo con todos los sensores funcionando.

Sin embargo, durante las pruebas posteriores se detectó que el BME280 dejó de responder en el bus I2C. El sistema entró en el bucle de espera del arranque (`Reintentando...`), confirmando que el sensor había dejado de funcionar. La causa probable fue un daño por sobretensión o una falla de fabricación del módulo.

## Tareas realizadas

### 1. Sustitución de BMP280 por BME280
- Retiro del BMP280 y conexión del BME280 en los mismos pines I2C.
- Verificación de lecturas: temperatura ~18 °C, humedad ~72 %, presión ~748 hPa.

**Responsables:**
- Juan David González 
- Jorge Luis Alarcón 

### 2. Decoración y cierre del enclosure
- Decoración exterior de la caja del proyecto.
- Organización interna del cableado.
- Montaje definitivo de todos los componentes dentro de la caja.

**Responsables:**
- Juan David González
- Jorge Luis Alarcón

## Problemas identificados
- **BME280 deja de funcionar:** tras un período de operación inicial correcto, el sensor dejó de responder en el bus I2C. El sistema quedó bloqueado en el bucle de detección. Causa probable: falla del módulo o daño por manejo.

## Acuerdos
- Evaluar reemplazo definitivo por un sensor alternativo (DHT22 para temperatura y humedad) dado que conseguir un tercer BME280 no es viable antes de la entrega.
- Jorge Luis Alarcón se encarga de adquirir el DHT22 el 18 de abril.

---

# ACTA DE REUNIÓN IV – PROYECTO IoT

## Fecha
18 de abril de 2026

## Integrantes
- Jorge Luis Alarcón
- Juan David González

## Objetivo
Adquirir e integrar el sensor DHT22 como reemplazo definitivo del BME280, y dejar el sistema completamente funcional con todas las variables operativas antes de la sustentación.

## Desarrollo de la reunión

Jorge Luis Alarcón adquirió un sensor DHT22 y realizó su integración al sistema. Se modificó el código para utilizar el DHT22 (temperatura y humedad, pin de datos único) en combinación con el BMP280 disponible (presión). Esta combinación cubre exactamente las mismas tres variables meteorológicas que el BME280 original: temperatura, humedad relativa y presión atmosférica.

El sistema fue probado y validado con las nuevas lecturas. Temperatura, humedad y presión respondieron dentro de los rangos esperados para el campus de la Universidad de la Sabana. El dashboard reflejó correctamente las tres variables y el histórico se actualizó sin errores.

## Tareas realizadas

### 1. Adquisición e integración del DHT22
- Compra del sensor DHT22.
- Conexión al ESP32: VCC → 3.3V, DATA → GPIO 4, GND → GND, resistencia pull-up de 10kΩ entre VCC y DATA.
- Actualización del código: reemplazo de la librería `Adafruit_BME280` por `DHT` + `Adafruit_BMP280`.

**Responsable:**
- Jorge Luis Alarcón

### 2. Validación del sistema completo
- Prueba de arranque con todos los sensores: PMS5003, DHT22, BMP280, MQ-135, OLED, LEDs, buzzer.
- Verificación del dashboard: valores actuales, histórico y botón de alarma funcionando.
- Confirmación de la restricción de acceso por WLAN.

**Responsable:**
- Jorge Luis Alarcón

## Resultado
Sistema completamente funcional con la siguiente configuración definitiva de sensores meteorológicos:

| Variable | Sensor | Protocolo |
|---|---|---|
| Temperatura | DHT22 | 1-Wire (GPIO 4) |
| Humedad relativa | DHT22 | 1-Wire (GPIO 4) |
| Presión atmosférica | BMP280 | I2C (0x76) |

## Acuerdos
- Documentar el cambio de sensores en la Wiki (páginas de Desarrollo por módulos y Autoevaluación).
- Sistema listo para sustentación el 20 de abril de 2026.
