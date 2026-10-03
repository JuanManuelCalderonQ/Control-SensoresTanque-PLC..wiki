---

## CODESYS: Lógica Ladder y Simulación HMI

En esta fase desarrollada en **CODESYS**, el control del tanque se implementó combinando la lógica de detección con un **sistema basado en temporizadores (control por tiempos)** para simular de forma realista el proceso dinámico de llenado y vaciado progresivo del fluido.

### 1. Lógica de Control por Temporización
A diferencia del control físico instantáneo por eventos, la simulación en CODESYS utiliza bloques de tiempo para modelar la transición continua del nivel del agua:

* **Temporizadores de Llenado/Vaciado (TON / TOF):** Se configuraron bloques de tiempo para simular la velocidad con la que la bomba o válvula llena el tanque, permitiendo que el fluido alcance secuencialmente los niveles de los sensores $B1$ (Fondo), $B2$ (Medio) y $B3$ (Alto).
* **Secuencia Temporal de Estados:**
  * **Tanque Vacío ($H4$):** Estado inicial antes de activar la temporización de llenado.
  * **Nivel Bajo ($H2$):** Se activa tras transcurrir el tiempo $T_1$ al sobrepasar el sensor de fondo $B1$.
  * **Nivel Correcto ($H1$):** Se activa tras el tiempo $T_2$ al llegar al sensor medio $B2$.
  * **Nivel Alto ($H3$):** Se activa tras el tiempo $T_3$ al alcanzar el sensor superior $B3$.
  * **Condición de Error ($H5$):** Se activa si los tiempos de respuesta entre sensores presentan una falla lógica o si se fuerza una lectura inconsistente.
* **Botón de Restablecimiento (*Reset*):** Reinicia los acumuladores de tiempo de los temporizadores, devolviendo el tanque a la condición inicial de reposo ($H4$).

#### Diagrama de Contactos con Temporización (Ladder en CODESYS)


<img width="1217" height="814" alt="Screenshot 2026-10-03 135504" src="https://github.com/user-attachments/assets/35bea809-7c2d-4922-9ece-023f8876029c" />

### 2. Interfaz HMI e Integración Gráfica
La pantalla de visualización HMI vincula directamente las variables temporizadas con la animación gráfica del sistema:

* **Nivel Dinámico del Tanque:** Utiliza una propiedad de rectángulo animado (*Height / Fill level*) cuya altura aumenta o disminuye proporcionalmente al tiempo transcurrido en el PLC.
* **Panel de Luces Piloto:** Muestra los 5 indicadores de estado ($H1$ a $H5$) encendiendo el color correspondiente según el avance del temporizador.
* **Controles Interactivos:** Incluye botones para activar la simulación, simular errores y ejecutar el *Reset* del sistema.

#### Captura de la Simulación HMI
![Simulación HMI CODESYS]
<img width="973" height="722" alt="Screenshot 2026-10-03 134712" src="https://github.com/user-attachments/assets/76ce3890-8111-484b-90c6-c000b423a45d" />
