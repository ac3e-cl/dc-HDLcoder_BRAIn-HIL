# Parte 1: Diseño de sistema en Simscape

[Simscape](https://www.mathworks.com/products/simscape.html) es un complemento de Simulink que permite diseñar, modelar y simular sistemas físicos ensamblando componentes fundamentales en esquemáticos. Se usará esta herramienta para hacer el diseño del buck/boost converter.

## Buck y Boost Converters por implementar

Usando nuevamente la imagen de la página principal como referencia:

![Boost y buck converter](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/a63dd33d9e84ddf40413bd8d28052cd93cf78332/img/boost_buck.svg)

Los parámetros que se implementarán para cada sistema son los siguientes:

- **Buck converter:**
    - Convierte de **12V** a **5V**.
    - $R = 10\; \Omega$
    - $L = 100 \;\mu \text{H}$
    - $C = 1000 \; \mu \text{F}$
    - Voltaje directo del diodo: $V_D = 0.5$ V
    - Periodo de conmutación del switch: $t = 40 \;\mu\text{s}$
    - Ciclo de trabajo del switch: $DC = 40\%$

- **Boost converter:**
    - Convierte de **24V** a **48V**.
    - $R = 50\; \Omega$
    - $L = 2500 \;\mu \text{H}$
    - $C = 2 \; \mu \text{F}$
    - Voltaje directo del diodo: $V_D = 0.5$ V
    - Periodo de conmutación del switch: $t = 20 \;\mu\text{s}$
    - Ciclo de trabajo del switch: $DC = 50\%$

> **RECORDAR QUE** el ejemplo que se seguirá principalmente a lo largo de este documento como referencia para las herramientas, imágenes, etc. será el **boost converter**. A pesar de esto, todo lo que sigue a continuación es aplicable para el buck converter, o incluso otra topología.


## Creación de sistema en Simscape

Simscape se utiliza similar tanto a Simulink como a otras herramientas de simulación de circuitos (como LTSpice). Con el botón de Library Browser, se puede acceder a los componentes eléctricos de Simscape accediendo a `Simscape > Foundation Library > Electrical`. Usando la topología del boost converter anterior, se puede armar el circuito:

![boost converter 1](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-boost1.png)

> Notar que para los sistemas de Simscape es necesario conectar el bloque **Solver Configuration**. Este bloque define configuraciones de solver para la simulación, y se describirá en más detalle en breve. No importa en qué parte del circuito se conecte.</br>
> **No olvidar colocar el símbolo de tierra.** (Se encuentra bajo el nombre de "Electrical Reference")

El switch depende de una señal externa para controlar su conmutación, y de momento no está conectado a nada. Simscape permite conectar bloques de Simulink al sistema mediante el bloque **Simulink-PS Converter**, y con esto se puede aprovechar el típico bloque de **Pulse Generator** para controlar el switch:

![Generador de pulsos](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-pulsegen.png)

Si ahora se desea simular y observar la señal del voltaje de salida (voltaje en la carga) como se haría en Simulink, se necesitan los siguientes elementos:

- **Voltage sensor:** elemento que emula un sensor de voltaje.
- **PS-Simulink Converter:** el opuesto al Simulink-PS Converter, convierte las señales de Simscape a señales de Simulink.

![Sensor de voltaje](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-vsensor.png)

Si se ejecuta la simulación por 0.002 segundos, se puede observar el voltaje de salida del boost converter:

![Simulación 1](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-sim1.png)

El sistema convierte 24V a 48V de la forma esperada.

Sin embargo, de momento solo se tiene como "entrada" al sistema el generador de pulsos que controla el switch; además, solo se está observando el voltaje de la carga, y típicamente también es de interés el observar el voltaje en el diodo y la corriente del inductor.

Para efectos de generación de código HDL, **lo que determina las entradas y salidas del sistema son los bloques *Simulink-PS* y *PS-Simulink*,** y si se desean observar voltajes y corrientes, hay que hacer uso de los bloques de **Voltage Sensor y Current Sensor**. Se puede además controlar externamente el voltaje de alimentación utilizando una fuente de voltaje controlada.

Por ende, el sistema termina viéndose de la siguiente manera:

![Boost converter completo en Simscape](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-boost-complete.png)

Ejecutando nuevamente la simulación:

![Simulación del boost converter completo](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-sim2.png)

> **Nota 1:**<br/>
> En la generación de código con HDL Coder, los puertos de entrada y salida al sistema tendrán el mismo nombre que los bloques PS<->Simulink en el circuito de Simscape, por lo que se recomienda renombrar estas instancias con nombres descriptivos como se hizo en el diagrama anterior.
> 
> **Nota 2:**<br/>
> Para señales periódicas como el tren de pulsos que controla el switch, es necesario insertar el bloque "Rate Transition" para evitar problemas de compatibilidad por trabajar con señales operando en distintos modos (en este caso, modo "contínuo"). El bloque se debe colocar de la siguiente manera:</br>
> ![Bloque Rate Transition](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-rate.png)
> 
> No olvidar volver a ejecutar la simulación para asegurarse de que no haya cambiado el comportamiento del sistema.

Con esto, el circuito se confirma operando de manera correcta.

## Bloque de Solver Configuration

Como se mencionó anteriormente, el bloque de Solver Configuration es necesario para la ejecución del sistema Simscape. Los parámetros que tiene por defecto son suficientes para hacer que se pueda ejecutar de forma contínua, como una simulación típica de Simulink. Sin embargo, para la generación de código HDL es importante ajustar algunos parámetros de modo que sea compatible con la herramienta HDL Coder.

![Ventana de Solver Configuration](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-solver.png)

Las configuraciones de interés para efectos de generación de código HDL son:

- **Use local solver:**<br/>
  Este es el más relevante, ya que permite configurar la frecuencia de muestreo del sistema en tiempo real. El tipo de solver ("Solver type") debe ser "Backwards Euler" o "Trapezoidal Rule", ya que solo estos permiten trabajar con punto fijo (discutido en la [sección 2](2-sschdl.md#consideración-importante-2)) [\[ref\]](https://la.mathworks.com/help/hdlcoder/ug/simscape-hdl-workflow-advisor-tips-and-guidelines.html). La mayoría de los casos, Backwards Euler es suficiente.<br/>
  En el caso del boost converter, se usará una frecuencia de muestreo de **1 MHz**, lo cual corresponde a un periodo de 1 $\mu\text{s}$.

- **Use fixed-cost runtime consistency iterations:**<br/>
  Al hacer click sobre la flecha a la izquierda de esta opción una vez habilitada, nos permite escoger la cantidad de iteraciones no lineares ("nonlinear iterations"). Este valor depende de la cantidad de estados del circuito, y suele tener un valor por defecto. Para el boost converter se configura en 3, pero como se verá más adelante, este número puede ser menor si es que la herramienta detecta que menos iteraciones son necesarias (lo cual implica menor uso de recursos de hardware). Por ahora, solo es importante que la opción "Use fixed-cost runtime consistency iterations" esté activada.

Se puede volver a ejecutar la simulación para asegurarse de que el comportamiento del sistema no haya cambiado. La configuración final del solver se ve así:

![Configuración final del solver](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-solver-f.png)

---
- [Volver a página principal](README.md)
- [Parte 2: Conversión de sistema con *Simscape Workflow Advisor*](2-sschdl.md)