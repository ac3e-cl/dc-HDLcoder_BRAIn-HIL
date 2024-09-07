# Parte 3: Consideraciones de modelo Simulink

> **Nota:**<br/>
> Para esta sección, es importante tener el modelo de implementación abierto (es decir, el archivo Simulink cargado), sino varias funciones realizadas por consola no funcionarán.

Una vez que SSC-HDL haya generado correctamente el modelo de implementación y se haya verificado que el comportamiento del sistema sigue siendo el esperado, se puede proceder a usar HDL Coder para generar el código HDL. Para esto, se debe realizar:

- **Ajustes de configuraciones en el archivo del sistema Simulink:**<br/>
  Configuraciones como la frecuencia de reloj de la plataforma objetivo y el lenguaje HDL que se usará para el código generado.
- **Análisis de camino crítico y timing:**<br/>
  HDL Coder provee una forma de estimar el camino crítico y detectar si hay problemas de timing. Si el sistema que se desea implementar resulta ser relativamente complejo, es posible que existan casos donde no se cumplan restricciones de timing, causando que el modelo falle.

Recordar que el archivo del modelo de implementación quedará en la ruta `\sschdl\nombre_modelo\gmStateSpaceHDL_nombre_modelo_fixpt.slx` (reemplazando `nombre_modelo` con el nombre colocado por el usuario). Por facilidad de trabajo, se recomienda mover este archivo a la carpeta principal y luego renombrarlo; para efectos del ejemplo, el nuevo nombre del archivo será `nombre_modelo_HDL.slx`.

## Configuración del modelo de implementación

### Nombre del subsistema HDL

Al abrir el modelo de implementación se verá algo como lo siguiente:

![Subsistema HDL](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/3-hdlsub.png)

Aquí, se puede distinguir el subsistema HDL en el bloque central, sus entradas por el lado izquierdo, y sus salidas por el lado derecho. Si se renombraron los bloques PS<->Simulink con nombres descriptivos como se recomendó en la sección anterior, las entradas y salidas del subsistema mantendrán estos nombres.

Al momento de generar el código, HDL Coder utiliza el nombre del bloque del subsistema HDL del modelo de implementación para nombrar el módulo en el código; por este motivo se sugiere renombrarlo apropiadamente, por ejemplo, a "Boost Converter", ya que si no se hace entonces el código se verá de la siguiente manera (SystemVerilog):

```sv
module HDL_Subsystem            /* nombre incorrecto */
        (   input logic clk,
            input logic reset,
            ...
        );
```

en lugar de:

```sv
module Boost_Converter          /* nombre CORRECTO */
        (   input logic clk,
            input logic reset,
            ...
        );
```

### Configuración del reloj de la FPGA, workflow, y lenguaje HDL

Si se accede a las configuraciones de HDL Coder (en `HDL Code > Prepare > Settings`) se puede configurar el lenguaje HDL de salida, el *workflow*, y la frecuencia de reloj de la FPGA objetivo.

![Configuración lenguaje HDL](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/3-language.png)<br/>
![Configuración frecuencia de reloj](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/3-clock.png)

- **Lenguaje HDL:**<br/>
  Configurado en nuestro caso para **SystemVerilog**, aunque en estricto rigor el lenguaje de elección no es importante, ya que Vivado soporta Verilog, SystemVerilog y VHDL.
- ***Workflow***:<br/>
  Permite escoger el propósito de la generación de código, y las opciones disponibles son *Generic ASIC/FPGA*, *FPGA-in-the-loop*, *Simulink Real-Time FPGA I/O*, y *IP Core Generation*. Ya que se planea insertar el módulo en BRAIn como parte de su *top module*, nos interesa la generación de código genérico (primera opción) o la generación de un núcleo IP (última opción). Para el ejemplo, se selecciona *Generic ASIC/FPGA*.
    - Si se selecciona *IP Core Generation*, la opción "Target Platform" debe estar en "Generic Xilinx Platform" como se muestra en la imagen, para poder así seleccionar la FPGA que se usa en BRAIn (la Artix7 XC7A35T, paquete `xc7a35tfgg484-2`).
- **Frecuencia Objetivo:**<br/>
  La FPGA de la BRAIn trabaja con un reloj de **100 MHz**.

Si se aplicaron correctamente las configuraciones del dispositivo FPGA al ejecutar SSC-HDL, entonces bajo "Tool and Device Settings" deberían estar automáticamente seteadas las partes correctas, como se ve en la imagen.

> **Nota:**<br/>
> Si no se encuentra la opción "Xilinx Vivado" en la lista para la opción "Synthesis Tool", se debe buscar en la carpeta de instalación de Xilinx Vivado la carpeta `bin` y el archivo `vivado.bat`. Normalmente la ruta completa es: `C:\Xilinx\Vivado\2023.2\bin\vivado.bat`.
> 
> Si no se puede seleccionar por tener una versión más reciente que la oficialmente soportada (Vivado 2023.1 es la versión más reciente que soporta oficialmente HDL Coder), entonces se puede utilizar el siguiente comando por consola en MATLAB:
> ```m
> hdlsetuptoolpath('ToolName', 'Xilinx Vivado', 'ToolPath', 'ruta completa de vivado.bat');
> ```
> Esta *Application Note* utiliza la versión **2023.2** y funciona sin problemas.

## Análisis de camino crítico y timing

HDL Coder crea un modelo de comportamiento llamado simplemente **modelo generado**, el cual replica el comportamiendo del código a generar a nivel de ciclo y a nivel de bit; es decir, está armado de forma que refleje el algoritmo a nivel de RTL.

Este modelo se crea aparte del código HDL final, y de hecho HDL Coder permite crearlo sin generar el código HDL como tal. Esto es muy útil, ya que HDL Coder provee una función para estimar el camino crítico (el camino de mayor latencia) del diseño a partir del modelo generado, y al desactivar la generación de código, el proceso iterativo de diseño se acelera considerablemente.

El flujo de trabajo es el siguiente:

![alt text](image.png)

HDL Coder tiene bases de datos de timing para ciertas plataformas por defecto, entre las cuales está incluída la familia `Xilinx Artix-7`, a la cual pertenece la FPGA de la BRAIn. Sin embargo, la base de datos incluida en HDL Coder es aquella del grado de velocidad `-1`, mientras que la FPGA de la BRAIn es de grado de velocidad `-2`. Esto no hace una gran diferencia, y de hecho, que HDL Coder tenga información sobre una familia de grado de velocidad ligeramente más lento juega a favor en cuanto a alcanzar los requisitos de timing del sistema.

Se puede utilizar el siguiente script de MATLAB (o por la consola) para cambiar las configuraciones necesarias para la estimación del camino crítico:

```m
hdlset_param('nombre_modelo','CriticalPathEstimation','on');
hdlset_param('nombre_modelo','GenerateHDLCode','off');
```

Luego, se puede ejecutar HDL Coder con el siguiente comando:

```m
makehdl('nombre_DUT')
```

> Notar que en este caso, **es el nombre del *módulo* (el subsistema HDL que se sugirió renombrar al inicio de esta sección)** el que debe ir en el comando, en vez del nombre del modelo; en el caso del boost converter de ejemplo, sería `'an_boost_HDL/Boost_Converter'`.

Si se realiza lo anterior correctamente, se verá lo siguiente por consola eventualmente:

![Mensajes de HDL Coder al generar estimación de camino crítico](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/3-criticalpathmessage.png)

Si se hace click sobre `hdlsrc\nombre_modelo_HDL\criticalPathEstimated.m`, se abrirá una ventana de Simulink que mostrará el submódulo donde se haya detectado el camino crítico, el camino crítico resaltado en azul, y el tiempo que se estima se demorará la FPGA en ejecutar el bloque de lógica combinacional:

![Camino crítico detectado](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/3-criticalpath.png)

Como se observa en la imagen anterior, en el caso del boost converter que se ha diseñado, el camino crítico detectado demora 27.07 nanosegundos en ejecutarse; esto es un problema, ya que el reloj de la FPGA de BRAIn es de 100 MHz, lo que equivale a un periodo de reloj de 10 nanosegundos. Esta configuración generará problemas de timing por *slack* negativo, y el módulo funcionará de manera impredecible.

> Para ver cómo arreglar los problemas de timing y camino crítico, referirse al siguiente enlace:<br/>
> [**Optimizaciones de timing mediante pipelining**](anexo/timing.md)

El buck converter no presenta problemas de timing si se procede como se ha explicado hasta ahora, por lo que se puede proceder normalmente.

---

Una vez completadas estas configuraciones, se pueden revertir aquellas que deshabilitan la generación de código para las estimaciones de timing:

```m
hdlset_param('nombre_modelo','CriticalPathEstimation','off');
hdlset_param('nombre_modelo','GenerateHDLCode','on');
```

---
- [Volver a página principal](README.md)
- [Parte 2: Conversión de sistema con *Simscape Workflow Advisor*](2-sschdl.md)
- [Parte 4: Generación de código HDL con *HDL Coder*](4-hdlcoder.md)