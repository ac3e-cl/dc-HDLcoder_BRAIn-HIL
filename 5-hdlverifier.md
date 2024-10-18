# Parte 5: Generación de modelo de verificación

Como complemento a HDL Coder, existe el add-on **HDL Verifier** para tomar el código HDL recién generado y generar un testbench para simular su comportamiento real a nivel de RTL.

Si bien este paso es opcional, es *altamente recomendable* llevarlo a cabo para realizar una última verificación de que el sistema modelado funciona correctamente, antes de su implementación real en la FPGA.

> **Antes de comenzar**, se recomienda crear una nueva carpeta donde trabajar, moviendo todos los archivos `.sv` recién generados a dicha carpeta y abriéndola en el workspace de MATLAB (**esto último es importante**, ya que de otro modo HDL Verifier no funcionará correctamente). Para esta application note, se creará la carpeta `hdlv` dentro de la ruta principal en la que se ha estado trabajando hasta ahora.

---

## Cosimulation Wizard de HDL Verifier

En un **proyecto vacío de Simulink**, se debe cargar el add-on de HDL Verifier. Después de guardar el proyecto Simulink, la ventana se verá de la siguiente manera:

![HDL Verifier en Simulink](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-hdlver.png)

Si "HDL Cosimulation" está seleccionada en las opciones del menú de la izquierda, en la barra de herramientas superior se verá el botón "Import HDL Files", el cual abrirá el *Cosimulation Wizard*. Esta herramienta generará un bloque de cosimulación en el proyecto de Simulink, y nos permitirá realizar una simulación tanto en Simulink (como se ha hecho hasta el momento) como en Vivado, por ende el nombre de cosimulación.

La simulación en Vivado se genera en la forma de un archivo *waveform data* de Vivado, con extensión `.wdb`. **Tener en cuenta que este archivo puede llegar a pesar varias decenas de MBs.**

### Tipo de cosimulación

En este paso se debe seleccionar el simulador HDL que se utilizará e indicar el lugar donde se encuentra el software. En este caso, se debe seleccionar "Vivado Simulator", y permitir utilizar el ejecutable de Vivado (si es que se tiene dentro de las variables del sistema), o entregar directamente la *carpeta* donde se aloja Vivado (la cual suele ser `C:\Xilinx\Vivado\2023.2\bin`).

![Tipo de cosimulación](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-cosimtype.png)

### Archivos HDL

Se agregan los archivos HDL recientemente generados por HDL Coder. El Cosimulation Wizard debería ser capaz de detectar automáticamente el *top module* a partir de estos archivos.

### Compilación de archivos HDL

HDL Verifier genera automáticamente varios comandos TCL para compilar los archivos HDL. Si bien el Cosimulation Wizard menciona que se pueden personalizar ciertos parámetros, por lo general se recomienda dejar estos comandos en su estado por defecto.

La compilación HDL puede demorar algunos minutos.

### Opciones de simulación

En este paso se da la opción de hacer *debug* a las señales internas. Si esta opción se deja en "off" u "on", **no se va a generar el archivo de *waveform data* de Vivado**, por lo que se debe configurar en "wave". No es necesario cambiar el tiempo de precisión.

![Opciones de simulación](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-simopts.png)

### Detalles de puertos de entrada/salida y señales de control

Los tres siguientes pasos muestran los puertos de entrada, salida, reloj, y reset. El Cosimulation Wizard automáticamente detecta el tipo de puerto y el tipo de dato de dicho puerto, pero se pueden ajustar manualmente de todos modos si el usuario desea mayor certeza.

#### Puertos de entrada y salida

![Puertos de entrada y salida](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-iop.png)

#### Detalles de puertos de salida

![Detalles de puertos de salida](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-outputp.png)

#### Detalles de reloj/reset

Para este paso debería estar el reloj en **10 nanosegundos** si fue correctamente configurada la frecuencia objetivo en la [sección 3](3-simulink.md).

Para el reloj, la cosimulación genera de forma automática un periodo de "condiciones iniciales" de la simulación, y aquí se puede seleccionar por cuánto tiempo se mantiene en alto la señal de reloj antes de que baje de nuevo. No hay problema con dejarlo en su valor por defecto, aunque se puede aumentar si así lo desea el usuario.

![Detalles de reloj/reset](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-clkrst.png)

### Alineamiento de tiempo de inicio

Una vez completados los pasos anteriores, el Cosimulation Wizard genera automáticamente un diagrama que muestra las condiciones iniciales de la cosimulación. Todo lo que se encuentra después de la línea roja muestra lo que el usuario puede controlar después de haber generado e instanciado el bloque de cosimulación.

![Diagrama de alineamiento de tiempo de inicio](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-sta.png)

Aquí se puede observar la señal de reset estando en alto por 8 nanosegundos y el reloj teniendo un periodo de 10 nanosegundos, como se configuró anteriormente. El usuario puede volver al paso anterior para ajustar la señal de reset si así lo desea.

### Generación del bloque de cosimulación

Por último, se debe seleccionar la escala de tiempo. Experimentalmente se ha determinado que permitir que la herramienta determine automáticamente la escala causa problemas al intentar armar el testbench. Lo que esta application note recomienda fuertemente es **considerar que 1 segundo corresponda a 10 ns en HDL**, de modo que coincida con el periodo del reloj de la FPGA de BRAIn.

![Generación del bloque de cosimulación](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-blockgen.png)


## Armado de testbench en Simulink

Cuando el Cosimulation Wizard termine de generar el bloque de cosimulación, éste será insertado en el proyecto vacío de Simulink.

![Bloque de cosimulación en Simulink](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-cosimblock.png)

Como el bloque está creado para esencialmente simular código HDL directamente en Simulink, esto permite armar un testbench sin que el usuario deba escribir código manualmente, simplemente utilizando bloques de Simulink comunes y conectando las señales apropiadas.

El bloque de "HDL Design DLL" tiene ciertas opciones reconfigurables al hacerle doble click, como reajustar la escala de tiempo o cambiar el tipo de dato de algún puerto. Si esto se hace, hay que posteriormente hacer doble click sobre el bloque celeste.

Para el caso del boost converter, así se verá el proyecto completo para la simulación en Simulink:

![Testbench en Simulink](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-testbench.png)

### Consideraciones:

- Como se definió que la escala temporal es "1 segundo en Simulink = 10 ns en HDL", todos los bloques de señales de entrada están configurados a trabajar basado en *samples* (muestras) en lugar de tiempo continuo, y con un Sample Time de **1**.
- Considerando que la señal de conmutación del switch fue diseñada para operar a un periodo de 20 $\mu\text{s}$, y considerando que la FPGA opera a un periodo de 10 ns, se tiene finalmente que, en cantidad de muestras, el periodo de la señal de pulso de Simulink es de 20 $\mu\text{s}$/10 ns = **2000 muestras**.
- Siguiendo con lo anterior, la señal de conmutación tiene un ciclo de trabajo del 50%, por lo que el bloque de pulsos tiene un ancho de pulso de **1000 muestras**.
- Todos los bloques de entrada deben tener un bloque de conversión de tipo de dato al tipo de dato de punto fijo que le corresponda. Revisar [sección 4](4-hdlcoder.md).<br/>
El bloque conectado a `clk_enable` debe ser configurado como tipo de dato "boolean" al hacerle doble click e ir a la pestaña "Signal Attributes".
- Todas las señales que se quieran observar se deben convertir a tipo de dato *double*.
- El tiempo de simulación que se usó anteriormente fue de 2 ms. Como ahora se está trabajando en muestras, 2 ms contra el reloj de la FPGA de 10 ns corresponde a un tiempo de simulación de 2 ms/10 ns = **200000 segundos**.
- Debido a lo anterior, el tiempo de ejecución de la simulación puede llegar a demorar varios minutos. Considerar además que, en conjunto con la simulación de Simulink, el bloque de cosimulación está también generando el archivo *waveform data* de Vivado.


## Simulación de señales en Vivado

Al terminar de ejecutarse el proyecto de Simulink, se creará el archivo `hdlverifier_cosim_waves.wdb` en la carpeta de trabajo. Este archivo se puede abrir para ver las señales desde el mismo simulador de Vivado. En el menú "Objects", se puede hacer click sobre cualquier señal y luego escoger "Add to Wave Window" para hacer que la ventana de la simulación aparezca, después de esto se puede simplemente arrastrar las señales de interés.

![Simulación de señales en Vivado](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/5-vivado.png)

Se puede observar que el código HDL funciona correctamente, este comportamiento demuestra que el sistema convierte los 24V de la entrada en una señal de 48V en la salida, coincidiendo con la simulación inicial desde el modelo de Simscape.


---
- [Volver a página principal](README.md)
- [Parte 4: Generación de código HDL con *HDL Coder*](4-hdlcoder.md)
- [Parte 6: Integración a BRAIn](6-brain.md)