# Implementación de un Boost/Buck Converter en FPGAs utilizando herramientas de MATLAB/Simulink para la plataforma BRAIn

*Cristian Andrés González Bustos*<br/>
*Universidad Técnica Federico Santa María*

# Tabla de contenidos

[TOC]

## Introducción

La simulación *hardware-in-the-loop*, y la implementación de modelos de electrónica de potencia en FPGAs (*field-programmable gate arrays*) se ha vuelto cada vez más relevante en el dominio de sistemas embebidos y aplicaciones de control en tiempo real. Esta *application note* provee una guía comprensiva para implementar el modelo de un *buck* y un *boost converter*, sistemas fundamentales de electrónica de potencia, en la plataforma de control en tiempo real **BRAIn del AC3E**, utilizando herramientas de **MATLAB** y **Simulink**. 

<!-- Sin embargo, el proceso de modelar estos sistemas análogos en el dominio digital está poco explorado y las herramientas existentes aún son relativamente nuevas y complicadas de usar, por lo que usuarios suelen tener que recurrir a realizar el proceso completo de forma manual (determinar las ecuaciones, discretizar, codificar, etc), proceso que se complejiza y ralentiza bastante mientras más grande es el sistema. -->

La plataforma BRAIn es una tarjeta de procesamiento de señales en tiempo real que integra un sistema de cómputo dual DSP + FPGA, y el modelo de FPGA que se encuentra en ésta es la **Artix XC7A35T**; dado que ésta es de gama baja, la *application note* se enfoca en optimizar el diseño en favor del rendimiento en lugar de precisión numérica.

A lo largo del documento, se describe el proceso desde el modelado del circuito, utilizando **Simscape** de Simulink, hasta la conversión del diseño en código HDL, su verificación, y finalmente su integración en BRAIn, utilizando **Vivado** de AMD. Al seguir estos pasos, ingenieros y desarrolladores serán capaces de implementar modelos de electrónica de potencia tanto en BRAIn como en otras plataformas o FPGAs.

![alt text](brain.png)

<!-- > \<imagen del sistema electrónico?\> \<foto del sistema real como "resultado final"?\> -->

<!-- ## Antecedentes?

> discutir la importancia de power elo, hablar de brain, desafíos de implementar power elo en fpgas? yo creo que algo así sería mejor en la memoria misma. -->

## Contexto y Vista General del Sistema

### Herramientas a utilizar

- MATLAB / Simulink
    - Simscape
    - Simscape HDL Workflow Advisor
    - HDL Coder
    - HDL Verifier
- Xilinx Vivado

### Diagrama de BRAIn

El siguiente diagrama muestra el sistema BRAIn. La FPGA presente en la tarjeta, encerrada en el recuadro rojo, es la **Artix XC7A35T**, y es en ésta donde se implementará el sistema.

![diagrama de BRAIn](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/10733e439bbd480a59d512ff3a0e3ef80968c4a6/img/image.png)

### Circuitos Buck/Boost Converter

Estos son los sistemas de electrónica de potencia cuyos modelos se implementarán en este documento.<br/>

![Boost y buck converter](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/a63dd33d9e84ddf40413bd8d28052cd93cf78332/img/boost_buck.svg)

Ambos convertidores son un ejemplo de fuentes conmutadas dc-dc, controladas por PWM, y son esenciales para varios sistemas de potencia gracias a su capacidad de aumentar o disminuir el voltaje de la entrada con un alto grado de eficiencia.

### Workflow

El siguiente diagrama muestra el flujo de trabajo general del proceso de generación de código HDL a partir del circuito del buck o boost converter.

1. El circuito se modela y simula en Simscape.
1. El modelo de *Simscape* se ejecuta a través de la herramienta *Simscape HDL Workflow Advisor* (`SSC-HDL`).
1. La herramienta SSC-HDL genera un modelo *Simulink* adaptado para generación de código HDL. Se puede realizar una segunda simulación para corroborar que no haya cambios en el comportamiento del sistema.
1. El modelo *Simulink* es procesado por la herramienta *HDL Coder*, el cual genera código HDL en el lenguaje escogido por el usuario (Verilog, SystemVerilog, VHDL).
1. Opcionalmente, se puede generar un nuevo modelo de verificación al procesar el código HDL recién generado a través de la herramienta *HDL Verifier*.
1. Finalmente, el código generado es implementado en la FPGA mediante Vivado.

![Workflow de generación de código](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/10733e439bbd480a59d512ff3a0e3ef80968c4a6/img/4-simscapeworkflow-DEGROUPED.svg)

En caso de que se siga el workflow completo, se tendría un total de 3 modelos del sistema:

- **Modelo Simscape:** Es el modelo inicial en alto nivel del sistema. Está hecho con la herramienta Simscape de Simulink, la cual permite diseñar y simular circuitos eléctricos.
- **Modelo de implementación en Simulink:** Es el modelo generado por el *Simscape HDL Workflow Advisor*. Dicha herramienta toma el circuito de Simscape y lo convierte a bloques de Simulink, de modo que el add-on *HDL Coder* pueda procesarlo, ya que éste no acepta diagramas de Simscape directamente.
- **Modelo de verificación:** Es el modelo generado por el add-on *HDL Verifier*. Se genera a partir del código HDL generado por *HDL Coder*, y a partir de éste también se puede obtener un archivo *waveform database* (`.wdb`) de Vivado, esencialmente funcionando como *testbench* del código recién generado.


## Pasos de Implementación

El proceso es prácticamente idéntico para tanto el boost como el buck converter (y debería serlo para cualquier otro sistema de electrónica de potencia); la distinción se hará cuando se observen ciertas dificultades en uno u otro, en otro caso se mostrará principalmente el **boost converter**.

> **Antes de comenzar:**
> 
> - Cabe señalar que las herramientas con las que se trabajará puede que arrojen errores por rutas muy largas.<br/>
> Considere trabajar en la ruta más corta posible antes de empezar. Es recomendable crear una carpeta de trabajo en el directorio `C:\`, como por ejemplo, `C:\BRAIn`.
>
> - Es importante trabajar al menos en la versión **R2024a Update 4 de MATLAB** para que las herramientas funcionen correctamente.
>
> - Se asume conocimiento previo de uso de Simulink y Vivado.

A continuación se listan las secciones del documento:

### 1. [Diseño de sistema en Simscape](1-diseno.md)
### 2. [Conversión de sistema con *Simscape Workflow Advisor*](2-sschdl.md)
### 3. [Consideraciones de modelo Simulink](3-simulink.md)
> #### 3.b [Análisis de camino crítico y timing](3-simulink.md/#markdown-header-analisis-de-camino-critico-y-timing)
### 4. [Generación de código HDL con *HDL Coder*](4-hdlcoder.md)
### 5. [Generación de modelo de verificación](5-hdlverifier.md)
### 6. [Integración a BRAIn](6-brain.md)

---

### Anexos:

#### - [Optimizaciones de timing mediante pipelining](anexo/timing.md)
#### - [Flasheo de memoria de FPGA de BRAIn](anexo/flasheo.md)
#### - [Pasos para integrar manualmente el módulo generado](anexo/integracion-brain-manual.md)

## Control mediante el DSP

Vestibulum auctor tincidunt purus, sit amet condimentum ipsum. Duis vehicula dui a purus tincidunt, a tempor nulla fermentum. Sed consequat urna id justo pharetra, id scelerisque quam fermentum. Donec fermentum, arcu non dictum fermentum, dui nisi fringilla urna, a vehicula nisl lorem ut tortor.

Phasellus nec purus nec risus pharetra vehicula. Nam malesuada ligula nec purus pharetra, eu pretium elit facilisis. Proin varius, tortor nec venenatis efficitur, metus lectus egestas sapien, id lacinia urna elit ac ligula. Donec vel sagittis elit, sit amet blandit ligula.