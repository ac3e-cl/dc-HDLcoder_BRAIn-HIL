# Pasos para integrar manualmente el módulo generado

## 1. Identificación de puertos de entrada y salida

Al realizar esto, se pueden identificar rápidamente los registros de escritura y lectura del módulo generado, junto con su resolución. En el caso del Boost Converter:

![Puertos del módulo](../img/6-1.png)

(También se puede ver rápidamente desde el módulo principal del código HDL generado.)

**Puertos de entrada:** **ESCRITURA**
- `clk_enable`: 1 bit
- `Pulse:` 32 bits
- `Vin`: 32 bits

**Puertos de salida: LECTURA**
- `ce_out`: 1 bit
- `Iind:` 32 bits
- `Vdiode`: 32 bits
- `Vout`: 32 bits

## 2. Registros del sistema

Las direcciones de memoria que se encuentran a libre disposición del usuario son aquellas comenzando desde `0x0400`. Recordar que cada registro es de 16 bits, y las direcciones caen en números pares.

Para los registros asociados a las entradas y salidas *del sistema modelado*, se asocia a cada puerto:

- un registro de escritura o lectura, y
- un nombre descriptivo.

Ya que los registros son de 16 bits, si un parámetro o variable es de más de 16 bits, **se deben utilizar dos registros** para almacenar su valor. Estos pueden entonces ser concatenados.

En el caso del Boost Converter:

Puerto de entrada (W) | Registro | Nombre
--- | --- | ---
`Pulse [31:16]` | `0x0400` | boost_pulse_hi_reg
`Pulse [15:0]` | `0x0402` | boost_pulse_lo_reg
`Vin [31:16]` | `0x0404` | boost_vin_hi_reg
`Vin [15:0]` | `0x0406` | boost_vin_lo_reg

Puerto de lectura (R) | Registro | Nombre
--- | --- | ---
`Iind [31:16]` | `0x0408` | boost_ind_hi_reg
`Iind [15:0]` | `0x040A` | boost_ind_lo_reg
`Vdiode [31:16]` | `0x040C` | boost_vd_hi_reg
`Vdiode [15:0]` | `0x040E` | boost_vd_lo_reg
`Vout [31:16]` | `0x0410` | boost_vout_hi_reg
`Vout [15:0]` | `0x0412` | boost_vout_lo_reg

> Recordar que las direcciones de los registros son números hexadecimales.

## 3. Registros de control

Además de los puertos de entrada y salida del sistema, HDL Coder genera dos señales *de control*: `clk_enable` y `ce_out`, ambos de 1 bit de resolución. No hay problema con utilizar un registro entero para cada uno, ya que BRAIn dispone de más de 200 millones de direcciones EMIF para ser utilizadas.

En el caso del Boost Converter:

Puerto | Tipo | Registro | Nombre
--- | --- | --- | ---
`clk_enable` | Escritura (W) | `0x0414` | boost_enable_reg
`ce_out` | Lectura (R) | `0x0416` | boost_done_reg

> **Observación**<br/>
> Solo se utiliza 1 bit de los 16 de cada registro, típicamente el bit 0 (aunque en estricto rigor podría ser cualquiera). Esto en SystemVerilog se denota como `boost_enable_reg[0]`, lo cual se verá en un paso siguiente.

## 4. Modificación de registros de BRAIn

En el repositorio del firmware FPGA de BRAIn existe el archivo `fpga_reg_defs.txt` en la carpeta `proj_scr`. En este archivo se encuentran todos los registros actualmente en uso de BRAIn, y es aquí donde se deben agregar los nuevos registros definidos.

El formato que sigue el archivo es:

```
reg_x_nnnn:

- x    : Escritura (w) o Lectura (r)
- nnnn : Dirección de memoria del registro
```

Siguiendo el ejemplo del Boost Converter, las nuevas líneas que se agregan al final del archivo `fpga_reg_defs.txt` son:

```
reg_w_0400
reg_w_0402
reg_w_0404
reg_w_0406
reg_r_0408
reg_r_040A
reg_r_040C
reg_r_040E
reg_r_0410
reg_r_0412
reg_w_0414
reg_r_0416
```

## 5. Ejecución de script TCL

Dentro de la carpeta `proj_scr` existe el archivo `create_emif_ess_source.tcl`, el cual debe ser ejecutado desde Vivado. Este script se encarga de regenerar el módulo EMIF de la FPGA con las nuevas direcciones definidas en el archivo de texto anterior.

De la misma forma en que se ejecutó el script TCL que creó el proyecto BRAIn, se deben ejecutar los siguientes comandos desde la consola de Vivado:

```tcl
cd C:/ruta/de/repositorio/proj
source -notrace ../proj_scr/create_emif_ess_source.tcl
```

Nuevamente recordando reemplazar `C:/ruta/de/repositorio/` con la ruta real del repositorio.

Cuando se haya finalizado de ejecutar, el módulo EMIF (`emif_ess.v`) habrá sido actualizado con los nuevos registros definidos por el usuario.

## 6. Modificación de *top module* para incluir nuevo sistema

### Crear nuevos registros

Se deben crear *wires* para los nuevos registros en el archivo `ace_top.v`. El lugar recomendado para agregar estos registros es en la línea 750, justo por sobre la instancia del módulo `synchronizer_core`. Cada *wire* debe ser del mismo tipo de dato: `wire [EMA_DATA_SIZE-1:0]`. (EMA_DATA_SIZE = 16)

Para el Boost Converter, los *wires* se ven de la siguiente forma:

```v
    // BOOST_CONVERTER
    wire    [EMA_DATA_SIZE-1:0] boost_pulse_hi_reg;     // Pulse
    wire    [EMA_DATA_SIZE-1:0] boost_pulse_lo_reg;
    wire    [EMA_DATA_SIZE-1:0] boost_vin_hi_reg;       // V_in
    wire    [EMA_DATA_SIZE-1:0] boost_vin_lo_reg;
    wire    [EMA_DATA_SIZE-1:0] boost_ind_hi_reg;       // I_ind
    wire    [EMA_DATA_SIZE-1:0] boost_ind_lo_reg;
    wire    [EMA_DATA_SIZE-1:0] boost_vd_hi_reg;        // V_diode
    wire    [EMA_DATA_SIZE-1:0] boost_vd_lo_reg;
    wire    [EMA_DATA_SIZE-1:0] boost_vout_hi_reg;      // V_out
    wire    [EMA_DATA_SIZE-1:0] boost_vout_lo_reg;
    wire    [EMA_DATA_SIZE-1:0] boost_enable_reg;       // clk_enable
    wire    [EMA_DATA_SIZE-1:0] boost_done_reg;         // ce_out
```

### Agregar registros a instancia de módulo EMIF

Los nuevos registros deben ser agregados como parámetros nuevos a la instancia del módulo `emif_ess` (antes de las líneas `/* CLOCK ENABLE DIVIDERS MODULES */`). Para el Boost Converter, se deben agregar las siguientes líneas:

```v
.reg_w_0400(boost_pulse_hi_reg),
.reg_w_0402(boost_pulse_lo_reg),
.reg_w_0404(boost_vin_hi_reg),
.reg_w_0406(boost_vin_lo_reg),
.reg_r_0408(boost_ind_hi_reg),
.reg_r_040A(boost_ind_lo_reg),
.reg_r_040C(boost_vd_hi_reg),
.reg_r_040E(boost_vd_lo_reg),
.reg_r_0410(boost_vout_hi_reg),
.reg_r_0412(boost_vout_lo_reg),
.reg_w_0414(boost_enable_reg),
.reg_r_0416(boost_done_reg)
```

### Instanciar el módulo nuevo

Finalmente, y asumiendo que ya se han cargado los archivos fuente del módulo generado por HDL Coder, se debe agregar al final del *top module*. La plantilla para agregar un módulo es la siguiente:

```v
nombre_modulo INSTANCIA (
    .clk(clk),
    .reset(rst),
    
    .clk_enable(modulo_enable_reg),
    .ce_out(modulo_done_reg),
    
    .entrada1(modulo_entrada1_reg),
    .entrada2(modulo_entrada2_reg),
    // ...
    .salida1(modulo_salida1_reg),
    .salida2(modulo_salida2_reg)
    // ...
)
```

Por ende, para el Boost Converter (revisar [sección 4](4-hdlcoder.md#código-hdl-resultante)), la instanciación del módulo se verá de la siguiente manera:

```v
Boost_Converter boost_ssc (
    .clk(clk),
    .reset(rst),
    
    .clk_enable(boost_enable_reg),
    .ce_out(boost_done_reg),
    
    .Pulse({boost_pulse_hi_reg, boost_pulse_lo_reg}),
    .Vin({boost_vin_hi_reg, boost_vin_lo_reg}),

    .Iind({boost_ind_hi_reg, boost_ind_lo_reg}),
    .Vdiode({boost_vd_hi_reg, boost_vd_lo_reg}),
    .Vout({boost_vout_hi_reg, boost_vout_lo_reg})
);
```

Observar que, como en este caso los puertos son de 32 bits y requieren dos registros, éstos se concatenan con `{}`.