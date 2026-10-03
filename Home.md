# Control de Nivel para Tanque de Fluidos

## 1. Descripción General del Proyecto

Este proyecto implementa un sistema de automatización para el control y monitoreo de nivel de un tanque de fluidos utilizando **tres sensores de entrada** ($B1$ Fondo, $B2$ Medio, $B3$ Alto) y **cinco indicadores de salida** ($H1$ a $H5$). 

El desarrollo se llevó a cabo en dos etapas complementarias:
* **Simulación en CODESYS:** Diagrama de contactos (Ladder) e interfaz HMI interactiva con animación dinámica del tanque y botón de restablecimiento manual (*Reset*).
* **Despliegue Físico con OpenPLC y Arduino:** Implementación en hardware real utilizando un microcontrolador **Arduino Uno R4 WiFi** programado en OpenPLC Editor, con entradas simuladas mediante **Dip-Switch** (configuración *pull-down*) y salidas visualizadas en **LEDs indicadores**.

---

## 2. Matriz de Lógica y Tabla de Verdad

El sistema opera bajo lógica combinacional estricta por eventos. La respuesta de las salidas frente a las combinaciones de los sensores es la siguiente:

| B3 (Alto) | B2 (Medio) | B1 (Fondo) | Estado del Tanque | Salida Activa | Función / Indicador |
| :---: | :---: | :---: | :--- | :---: | :--- |
| 0 | 0 | 0 | Tanque Vacío | **H4** | LED Vacío (Pin 8) |
| 0 | 0 | 1 | Nivel Bajo | **H2** | LED Bajo (Pin 9) |
| 0 | 1 | 1 | Nivel Correcto | **H1** | LED Correcto (Pin 10) |
| 1 | 1 | 1 | Nivel Alto / Rebosamiento | **H3** | LED Alto (Pin 11) |
| *Cualquier otra combinación de error* | Inconsecuencia de Sensores | **H5** | Alarma de Error (Pin 12) |

### Ecuaciones Booleanas de Salida
* $H4\_Vacio = \overline{B3} \cdot \overline{B2} \cdot \overline{B1}$
* $H2\_Bajo = \overline{B3} \cdot \overline{B2} \cdot B1$
* $H1\_Correcto = \overline{B3} \cdot B2 \cdot B1$
* $H3\_Alto = B3 \cdot B2 \cdot B1$
* $H5\_Error = (B2 \cdot \overline{B1}) + (B3 \cdot \overline{B2})$

---

## 3. Asignación de Hardware y Pin Mapping

### Entradas (Sensores)
* **Pin 2 (`%IX0.0`):** Sensor $B1$ (Fondo) $\rightarrow$ Dip-Switch Posición 1 + Resistencia $10\text{ k}\Omega$ Pull-Down.
* **Pin 3 (`%IX0.1`):** Sensor $B2$ (Medio) $\rightarrow$ Dip-Switch Posición 2 + Resistencia $10\text{ k}\Omega$ Pull-Down.
* **Pin 4 (`%IX0.2`):** Sensor $B3$ (Alto) $\rightarrow$ Dip-Switch Posición 3 + Resistencia $10\text{ k}\Omega$ Pull-Down.

### Salidas (LEDs Indicadores)
* **Pin 8 (`%QX0.0`):** LED $H4$ (Vacío) + Resistencia $220\ \Omega$ a GND.
* **Pin 9 (`%QX0.1`):** LED $H2$ (Bajo) + Resistencia $220\ \Omega$ a GND.
* **Pin 10 (`%QX0.2`):** LED $H1$ (Correcto) + Resistencia $220\ \Omega$ a GND.
* **Pin 11 (`%QX0.3`):** LED $H3$ (Alto) + Resistencia $220\ \Omega$ a GND.
* **Pin 12 (`%QX0.4`):** LED $H5$ (Error) + Resistencia $220\ \Omega$ a GND.
