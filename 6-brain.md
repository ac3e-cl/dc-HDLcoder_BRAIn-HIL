# Parte 6: Integración a BRAIn

Una vez que se tiene el código HDL generado y validado, se puede proceder a implementar el nuevo módulo dentro de la plataforma BRAIn. El proceso para realizar esto se describe a grandes rasgos a continuación:

1. Identificar claramente los puertos de entrada y salida, junto con su resolución en bits.
1. Definir los registros en BRAIn correspondientes a las entradas y salidas del sistema.
1. Definir los registros en BRAIn correspondientes a las señales de control y flags.
1. Modificar el archivo de texto que contiene los registros de BRAIn.
1. Ejecutar el script TCL que genera el nuevo módulo EMIF automáticamente.
1. Modificar el *top module* de BRAIn para incluir los nuevos registros e instanciar el módulo.
1. Sintetizar y flashear BRAIn.

<!-- Se ha creado una simple GUI en Python para manejar este proceso. Sin embargo, si el usuario desea hacer la integración de forma manual, o corroborar que la implementación se ha llevado a cabo correctamente, también se tiene una pequeña guía con los detalles de implementación. -->

Se ha desarrollado una guía con los detalles de la integración manual a BRAIn, con un enlace disponible más adelante en esta sección.

## Consideración previa

Para esta sección, es necesario tener descargado el **repositorio del firmware FPGA de BRAIn** (los repositorios "ace_fpga_ess" y "ace_fpga_core"), y **estar en la rama `master_gamma` para ace_fpga_ess**. Dentro de este último repositorio se encuentra la carpeta `proj_scr`, donde el usuario puede encontrar el script TCL `create_project.tcl`. Este script se ejecuta desde Vivado.

Al abrir Vivado, se puede acceder a la consola TCL:

![Consola TCL de vivado](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/6-5.png)

Y posteriormente se deben ejecutar los siguientes comandos:

```tcl
set proj_dir "C:/ruta/de/repositorio/proj_scr"
cd $proj_dir
source -notrace create_project.tcl
```

> Se debe reemplazar `C:/ruta/de/repositorio/` con la ruta real del repositorio del firmware FPGA. Importante usar las barras frontales (`/`) en lugar de las barras inversas (`\`).

Esto creará un proyecto Vivado del firmware FPGA de la BRAIn dentro del nuevo directorio `proj`, con el nombre `ace_top.xpr`.

Con esto, se puede proceder a cargar:

- los archivos fuente al proyecto agregando los directorios `ace_fpga_ess/src/hdl` y `ace_fpga_core/src/hdl`.
- los archivos de constraints, agregando el directorio `ace_fpga_ess/src/constraints`.
- el módulo HDL generado por HDL Coder, agregando el directorio donde el usuario escogió generarlo.

## Interfaz de BRAIn

Recordar que BRAIn consiste en un sistema de cómputo dual DSP + FPGA:

![diagrama de BRAIn](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/10733e439bbd480a59d512ff3a0e3ef80968c4a6/img/image.png)

La comunicación DSP<->FPGA se logra mediante el EMIF (*external memory interface*) de la DSP, la cual se conecta a la FPGA. El intercambio de información se realiza mediante registros que el usuario puede definir en la FPGA, y estos pueden ser de tipo escritura o tipo lectura.

Cada registro es de 16 bits de largo, y tiene una dirección hexadecimal en memoria asociada. La distancia en memoria entre dos registros es de dos bytes. Por ejemplo, dos registros contiguos pueden ser `0x600030A0` y `0x600030A2`. Al momento de agregar o modificar registros, solo es necesario tomar en cuenta los últimos 4 dígitos.

## Integración

### * Mediante herramienta Python:

*(por desarrollar)*
<!-- Descargar el programa Python desde el siguiente enlace: [**link**](hola)<br/>
Requiere Python 3 instalado en la máquina del usuario. -->

### * Proceso manual:

Dirigirse a [**Pasos para integrar manualmente el módulo generado**](anexo/integracion-brain-manual.md).

## Sintetización y flasheo en BRAIn

Después de haber completado la integración del módulo generado en BRAIn, se puede proceder a sintetizar el código HDL y generar el bitstream, con el cual se puede flashear la memoria NAND de la BRAIn.

Los reportes post-implementación de Vivado muestran la utilización de recursos e información de timing:

![Uso de recursos %](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/6-7-1.png)
![Uso de recursos absoluto](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/6-7-2.png)
![Reporte de timing](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/6-7-3.png)

Si las optimizaciones de timing y camino crítico se realizaron correctamente anteriormente, se debería ver algo similar a lo anterior en el reporte de timing, donde no se observan problemas.

> Para más detalles sobre cómo flashear la BRAIn con el nuevo bitstream, referirse al siguiente enlace:<br/>
> [**Flasheo de memoria de FPGA de BRAIn**](anexo/flasheo.md)

---
- [Volver a página principal](README.md)
- [Parte 5: Generación de modelo de verificación](5-hdlverifier.md)