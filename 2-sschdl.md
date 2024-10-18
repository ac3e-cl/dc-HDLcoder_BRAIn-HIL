# Parte 2: Conversión de sistema con *Simscape Workflow Advisor*

Dado que la herramienta de generación de código HDL de Simulink ("HDL Coder") no funciona correctamente con modelos Simscape directamente, existe una herramienta específicamente hecha para convertir estos modelos a un equivalente de Simulink que sí pueda ser procesado por HDL Coder. Esta herramienta es *Simscape HDL Workflow Advisor*, abreviado *SSC-HDL* desde ahora en adelante.

En resumidas cuentas, SSC-HDL se encarga de asegurarse de que el modelo sea compatible con HDL Coder, y luego convierte el sistema en un espacio de ecuaciones discretas que posteriormente utiliza para generar el **modelo de implementación**, el cual estará ajustado a la FPGA objetivo.

Este modelo de implementación no es más que el mismo sistema de Simscape, pero solo utilizando bloques de Simulink y cuya configuración esté optimizada para HDL, de modo que pueda ser procesado por HDL Coder.

La herramienta se ejecuta con el comando en consola de MATLAB:

```matlab
sschdladvisor('nombre_modelo')
```

donde `"nombre_modelo"` corresponde al nombre del archivo `.slx` que contiene el sistema Simscape. No es necesario tener el archivo de Simulink abierto durante el proceso.

## Lista de pasos de SSC-HDL

El flujo de SSC-HDL consiste principalmente en tres pasos:

- check de compatibilidad
- generación de ecuaciones a partir del modelo
- generación de modelo de implementación

![Pasos del "Simscape HDL workflow advisor"](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/2-sschdlwfa.png)

A continuación se elabora más acerca de cada uno.

## Paso 1.1: "Check solver configuration"

SSC-HDL se asegura de que la configuración del *solver* del sistema Simscape (recordar sección anterior) sea la adecuada para la generación de código.

### * Observación

Es posible que al ejecutar este paso, se obtenga el siguiente mensaje de advertencia:

> ***Warning***<br/>
> *To use equations optimized for FPGA HIL, in the Configuration Parameters dialog box, navigate to the Hardware Implementation pane and set the 'Device vendor' to 'ASIC/FPGA'. **Click here to use FPGA HIL optimized equations**.*

SSC-HDL se encargará de cambiar la configuración relevante al hacer click sobre el texto y ejecutar nuevamente el paso, y la advertencia desaparecerá.

## Paso 1.2: "Check model compatibility"

Este paso se asegura de que no existan bloques o componentes no compatibles o soportados por HDL Coder.

Existe la posibilidad de que SSC-HDL arroje advertencias al usar ciertos componentes no lineales, para los cuales sugiere utilizar su equivalente de otra librería de Simscape (por ejemplo, sugiere que se utilicen los diodos de la librería "Simscape Electrical" en lugar de aquellos de la librería "Simscape Foundation Library"). Esto **no es crítico** y puede ser ignorado, si así lo desea el usuario; el sistema funcionará correctamente de todos modos.

## Paso 2: "State-space conversion"

Para generar el modelo de implementación, este paso simula el sistema Simscape para extraer las ecuaciones diferenciales que lo modelan y luego las discretiza, generando a partir de éstas un modelo de estado de espacios que representa el sistema.

Este paso es más bien "caja negra", y no es necesario entender qué hace internamente. Una vez terminado correctamente, mostrará información como la frecuencia de muestreo del sistema, la cantidad de estados de la red, y la cantidad de entradas y salidas.

### * Observación

Como se mencionó en la sección 1 (Diseño de sistema en Simscape), es posible que el sistema requiera menos iteraciones de las que uno configura en el bloque *solver configuration*, y se llegaría a tener la siguiente advertencia:

> ***Warning***<br/>
> The Nonlinear iterations parameter value 'x' is greater than the minimum number of iterations for convergence. To help the simulation run with a higher sampling rate, in the Solver Configuration block, set Nonlinear iterations to 'y'.

donde `x` e `y` son números determinados por SSC-HDL. Al realizar el cambio correspondiente en el *solver configuration*, la advertencia desaparecerá.


## Paso 3.1: "Set target"

En este paso se especifica la herramienta de síntesis, a partir de la cual SSC-HDL actualiza la lista de FPGAs que se pueden escoger como modelo de hardware objetivo.

Como la tarjeta BRAIn tiene una **Artix XC7A35T**, específicamente el paquete **xc7a35tfgg484-2**, se debe seleccionar:

- "Synthesis Tool": **Xilinx Vivado**
- "Family": **Artix7**
- "Device": **xc7a35t**
- "Package": **fgg484**
- "Speed": **-2**

La configuración se debe ver de la siguiente manera:

![configuración de target](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/a63dd33d9e84ddf40413bd8d28052cd93cf78332/img/2-target.png)

## Paso 3.2: "Generate implementation model"

Finalmente esta tarea es aquella que genera el modelo de implementación. Aquí se puede hacer una última configuración, la cual corresponde al **tipo de dato de precisión que se implementará en el modelo**. Esto es muy importante ya que los tipos de datos reales son complejos de implementar en hardware, y pueden llegar a consumir muchos recursos en la FPGA. Se tienen como opciones los tipos de dato *punto fijo* y *punto flotante*.

Por esta razón, la configuración "Data type precision" se dejará en la opción **Fixed-point**. Dado que, por lo general, los sistemas de electrónica de potencia no requieren precisión decimal tan alta cuando se quiere realizar modelos que emulen sistemas reales, trabajar con punto fijo en lugar de punto flotante cumple con nuestros propósitos de generar modelos optimizados en rendimiento y uso de recursos.

Al seleccionar "Fixed-point", aparece un nuevo campo "Fixed-point word length", que corresponde a la resolución en bits de los tipos de datos reales. En la plataforma BRAIn, la forma de controlar parámetros y leer valores de la FPGA es mediante registros de 16-bits de largo que se leen/escriben desde el DSP mediante código C. Por esta razón, es recomendable que el valor de este campo en SSC-HDL comience en `16`. La configuración final se debe ver así:

![Configuración punto fijo final](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/a63dd33d9e84ddf40413bd8d28052cd93cf78332/img/2-fixed-point.png)

### CONSIDERACIÓN IMPORTANTE #1

A veces, seleccionar `16` como resolución de bits de los tipos de dato punto fijo puede llegar a ser insuficiente; para el **boost converter** si se selecciona `16` como longitud de palabras para punto fijo, al simular el modelo de implementación se verá que el comportamiento del sistema ha cambiado totalmente:

Simulación de modelo Simscape | Simulación de modelo Simulink con resolución 16-bits
--- | ---
![Simulación del boost converter original](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/1-sim2.png) | ![Simulación 16-bits](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/2-sim-16.png)

En estos casos, se recomienda aumentar en `8` bits la resolución hasta que el problema se solucione. Para el boost converter, una resolución de `32` bits es necesaria para lograr que el sistema no cambie su comportamiento.

Se sugiere que no se llegue a usar una resolución mayor a 32-bits, ya que el uso de recursos aumenta considerablemente y además se vuelve complicado controlar los parámetros desde el DSP de la BRAIn. Con 32-bits, es posible utilizar dos registros de 16-bits concatenados, por lo que hasta este punto es viable.


### CONSIDERACIÓN IMPORTANTE #2

Es posible que al diseñar el modelo de Simscape manualmente y ejecutar todo el workflow descrito anteriormente, se obtenga el siguiente mensaje de advertencia:

> ***Warning***<br/>
> Run hdlsetup on the model 'nombre_modelo' to modify configuration parameter values recommended for HDL code generation and rerun the workflow. Generated implementation model 'gmStateSpaceHDL_nombre_modelo_fixpt' with the 'HDL settings'. The HDL Algorithm requires latency. Each output port experiences 1 additional delay.

Si bien es posible generar código HDL a partir del modelo que genera (archivo `gmStateSpaceHDL_nombre_modelo_fixpt.slx`), experimentalmente se ha determinado que este modelo suele ser muy defectuoso en cuanto a uso de recursos o incluso comportamiento, por lo que ***se sugiere fuertemente*** no ignorar esta advertencia.

Para arreglar este error, se debe cerrar SSC-HDL y luego se debe ejecutar en la consola de MATLAB lo siguiente:

```matlab
hdlsetup('nombre_modelo')
```

Este comando automáticamente cambiará varias configuraciones del archivo `.slx` para adaptarse a la generación de código HDL. Posteriormente, simplemente hay que ejecutar nuevamente SSC-HDL y proceder normalmente.

### CONSIDERACIÓN IMPORTANTE #3

SSC-HDL determina automáticamente la posición del punto decimal de los puertos de entrada/salida, junto con su asignación (con o sin signo). Esto lo hace analizando los valores que toman estos puertos durante la simulación interna, y por ende el usuario no tiene control *directo* sobre esto (a diferencia de la resolución en bits/largo de la palabra).

Por ejemplo:

- Si el máximo valor que toma un puerto de entrada es `50`, entonces *todos* los puertos de entrada tendrán **6** bits para la parte entera (`d50 = b110010`), y **26** bits para la parte decimal.
- Si el máximo valor que alcanza un puerto de salida es `68`, y además otra salida toma valores *negativos*, entonces *todos* los puertos de salida tendrán **8** bits para la parte entera: *7* bits por el `68` (`d68 = b1000100`), y *1* bit para representar el signo negativo.

Es importante tener esto en cuenta si existe la posibilidad de que el usuario quiera utilizar otros valores para probar el código generado, ya que se podría llegar a tener problemas de *overflow* o similar. En este caso, se sugiere que, al simular el modelo en Simscape, las entradas pasen por un **rango de valores constantes**.

## Modelo de implementación generado

Si todo está en orden, se debería ver el siguiente mensaje al ejecutar el último paso:

![generación de modelo de implementación](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/2-imp-model-gen.png)

El archivo queda guardado en la ruta `\sschdl\nombre_modelo\gmStateSpaceHDL_nombre_modelo_fixpt.slx`

## Simulación de modelo de implementación

El modelo de implementación encapsula el sistema Simscape de modo que los bloques PS<->Simulink se vuelven sus puertos de entrada y salida. Ya que mantiene el bloque de Scope del sistema original, se puede volver a ejecutar la simulación para corroborar que el comportamiento del sistema no ha cambiado.

![Modelo de implementación](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/2-imp-model.png)<br/>
![Simulación md. de imp.](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/2-sim-32.png)

---
- [Volver a página principal](README.md)
- [Parte 1: Diseño de sistema en Simscape](1-diseno.md)
- [Parte 3: Consideraciones de modelo Simulink](3-simulink.md)