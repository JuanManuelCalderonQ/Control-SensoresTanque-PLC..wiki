```markdown

```

---

## OpenPLC y Despliegue en Hardware (Arduino Uno R4)

En esta fase se realizó la implementación física del sistema sobre una tarjeta **Arduino Uno R4 WiFi** programada mediante **OpenPLC Editor**, ejecutando la lógica combinacional por eventos en tiempo real.

### 1. Programación en OpenPLC Editor

* **Tabla de Variables del PLC:**
* **Entradas Digitales:** `%IX0.0` (Sensor B1), `%IX0.1` (Sensor B2) y `%IX0.2` (Sensor B3).
* **Salidas Digitales:** `%QX0.0` (LED H4), `%QX0.1` (LED H2), `%QX0.2` (LED H1), `%QX0.3` (LED H3) y `%QX0.4` (LED H5).


* **Estructura Ladder (Rungs 1 al 5):** Implementación de la lógica combinacional para la activación de las salidas de estado y detección de error.
* **Configuración de Pin Mapping:** Vinculación explícita de las direcciones del PLC con los pines físicos del microcontrolador:
* **Entradas:** Pin 2 (`%IX0.0`), Pin 3 (`%IX0.1`), Pin 4 (`%IX0.2`).
* **Salidas:** Pin 8 (`%QX0.0`), Pin 9 (`%QX0.1`), Pin 10 (`%QX0.2`), Pin 11 (`%QX0.3`), Pin 12 (`%QX0.4`).



#### Lógica y Tabla de Pin Mapping en OpenPLC

---

### 2. Circuito Eléctrico y Montaje Físico

El montaje en protoboard integra las etapas de acondicionamiento de señales de entrada y protección de salidas:

* **Etapa de Entradas (Dip-Switch con Pull-Down):**
* La parte superior del Dip-Switch se alimenta directamente con **5V**.
* Las terminales inferiores se conectan a los pines de entrada **2, 3 y 4** del Arduino.
* Se conectan 3 resistencias de **10 kΩ** desde las salidas del Dip-Switch hacia el riel negativo (**GND**), garantizando lecturas estables de `0` lógico cuando las palancas están desactivadas.


* **Etapa de Salidas (Indicadores LED):**
* Los pines **8, 9, 10, 11 y 12** se conectan directamente a los ánodos de los 5 LEDs.
* Se conecta una resistencia limitadora de **220 Ω** en serie desde el cátodo de cada LED hacia la línea de masa común (**GND**).

<img width="1319" height="585" alt="Screenshot 2026-10-03 135948" src="https://github.com/user-attachments/assets/b186b321-c7e2-4ae0-b425-a887171a12d2" />

### 3.Vista ladder de openPLC

<img width="991" height="899" alt="Screenshot 2026-10-03 140103" src="https://github.com/user-attachments/assets/ed71f58e-85fb-49a5-8fb7-9e75f707529b" />
