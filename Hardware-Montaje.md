## Hardware y Guía de Conexión

En esta sección se detalla el procedimiento paso a paso para realizar el montaje eléctrico en la protoboard utilizando la tarjeta **Arduino Uno R4 WiFi**. Para la simulación física, los tres sensores de nivel ($B1, B2, B3$) se reemplazan por un **Dip-Switch** en configuración **Pull-Down**.

### 1. Tabla de Mapeo de Conexiones de Hardware

| Componente Físico | Pin Arduino | Dirección PLC | Tipo de E/S | Esquema de Conexión Física |
| --- | --- | --- | --- | --- |
| **Dip-Switch Pos. 1 (Sensor B1)** | Pin 2 | `%IX0.0` | Entrada Digital | Terminal superior a **5V** \| Terminal inferior a **Pin 2** + Resistencia **10 kΩ** a **GND** |
| **Dip-Switch Pos. 2 (Sensor B2)** | Pin 3 | `%IX0.1` | Entrada Digital | Terminal superior a **5V** \| Terminal inferior a **Pin 3** + Resistencia **10 kΩ** a **GND** |
| **Dip-Switch Pos. 3 (Sensor B3)** | Pin 4 | `%IX0.2` | Entrada Digital | Terminal superior a **5V** \| Terminal inferior a **Pin 4** + Resistencia **10 kΩ** a **GND** |
| **LED H4 (Tanque Vacío)** | Pin 8 | `%QX0.0` | Salida Digital | Pin 8 a Ánodo (+) \| Cátodo (-) con resistencia **220 Ω** a **GND** |
| **LED H2 (Nivel Bajo)** | Pin 9 | `%QX0.1` | Salida Digital | Pin 9 a Ánodo (+) \| Cátodo (-) con resistencia **220 Ω** a **GND** |
| **LED H1 (Nivel Correcto)** | Pin 10 | `%QX0.2` | Salida Digital | Pin 10 a Ánodo (+) \| Cátodo (-) con resistencia **220 Ω** a **GND** |
| **LED H3 (Nivel Alto)** | Pin 11 | `%QX0.3` | Salida Digital | Pin 11 a Ánodo (+) \| Cátodo (-) con resistencia **220 Ω** a **GND** |
| **LED H5 (Error / Alarma)** | Pin 12 | `%QX0.4` | Salida Digital | Pin 12 a Ánodo (+) \| Cátodo (-) con resistencia **220 Ω** a **GND** |

---

### 2. Instrucciones Paso a Paso para el Cableado

1. **Alimentación General:**
   * Conecta el pin **5V** del Arduino al riel positivo (+ / rojo) de la protoboard.
   * Conecta el pin **GND** del Arduino al riel negativo (- / azul) de la protoboard.

2. **Conexión de Entradas (Dip-Switch con Pull-Down):**
   * Conecta la pata superior de cada interruptor del Dip-Switch directamente al riel de **5V**.
   * Conecta la pata inferior de los interruptores 1, 2 y 3 a los **Pines Digitales 2, 3 y 4** del Arduino.
   * Conecta una resistencia de **10 kΩ** desde cada pin de entrada (2, 3 y 4) hacia el riel negativo (**GND**). Esto fija un estado `0` lógico cuando el switch está apagado.

3. **Conexión de Salidas (Indicadores LED):**
   * Conecta cables desde los **Pines Digitales 8, 9, 10, 11 y 12** hacia la pata larga (Ánodo) de los LEDs $H4, H2, H1, H3$ y $H5$.
   * Conecta una resistencia de **220 Ω** desde la pata corta (Cátodo) de cada LED hacia el riel negativo (**GND**).

---

### 3. Lista de Materiales e Insumos

| Elemento | Cantidad | Función en el Sistema |
| --- | --- | --- |
| **Arduino Uno R4 WiFi** | 1 | Tarjeta de control y ejecución del programa OpenPLC. |
| **Protoboard (Breadboard)** | 1 | Base para el armado del circuito eléctrico. |
| **Dip-Switch (3 posiciones)** | 1 | Conmutador para simular manualmente los sensores $B1, B2$ y $B3$. |
| **LEDs Indicadores** | 5 | Visualización física de los estados del tanque ($H1$ a $H5$). |
| **Resistencias de 10 kΩ** | 3 | Resistencias de acoplamiento *Pull-Down* para las entradas. |
| **Resistencias de 220 Ω** | 5 | Resistencias limitadoras de corriente para protección de los LEDs. |
| **Cables Jumper (Macho-Macho)** | Varios | Conectores para líneas de señal, alimentación y masa. |