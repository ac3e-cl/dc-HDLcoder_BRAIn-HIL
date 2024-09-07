# Parte 4: Generación de código HDL con *HDL Coder*

Con las configuraciones y consideraciones del modelo de implementación ya tomadas en cuenta, se puede proceder a la generación de código HDL como tal.

Como fue mencionado al final de la sección anterior, se debe desactivar la generación del modelo de estimación de timing, y reactivar la opción de generación de código:

```m
hdlset_param('nombre_modelo','CriticalPathEstimation','off');
hdlset_param('nombre_modelo','GenerateHDLCode','on');
```

Finalmente, generar el código **a partir del subsistema HDL** (NO el modelo completo), con el comando `makehdl`:

```m
makehdl('nombre_DUT')
```

(Recordar que, para el ejemplo del boost converter, `nombre_modelo` sería `an_boost_HDL`, y `nombre_DUT` sería `an_boost_HDL/Boost_Converter`).

La generación tardará un par de minutos. Cuando esté completa, MATLAB automáticamente generará un reporte a partir del código generado. El usuario se puede sentir en la libertad de revisar este reporte en su totalidad, pero en su mayoría no se profundizará en éste para esta application note.

Existe una sección del reporte que sí se recomienda que se revise, y es la sección del reporte de interfaz de código:

![Reporte de interfaz de código](https://bitbucket.org/ac3edesarrollo/dc-hdlcoder_brain-hil/raw/ddfbf133d93063270c9c4a1f1f49811583dcbd70/img/4-codeint.png)

Esta sección muestra el tipo de dato de cada puerto del código HDL generado. Como trabajamos con punto fijo de 32-bits, se sabe que cada puerto definido por el usuario será de ese tipo; sin embargo, la información relevante aquí es la posición de la coma decimal y también si el tipo de dato es con o sin signo. Esto no se puede configurar por el usuario, ya que SSC-HDL es quien determina automáticamente esto dependiendo de los valores que tomen los puertos al momento de realizar su simulación interna, y por esta razón es que es necesario revisar esta sección para saber exactamente qué tipo de dato de punto fijo le corresponde a cada puerto.

Típicamente SSC-HDL asigna el mismo tipo de dato a las entradas/salidas. En el caso del boost converter:

- **Pulse/Vin:** Ambos puertos son de tipo punto fijo sin signo, con 5 bits para la parte entera y 27 bits para la parte decimal. Esto es porque *Vin* toma el valor **24**, el cual requiere 5 bits para ser representado como entero (`d24 = b11000`).
- **Iind/Vdiode/Vout:** Estos puertos son de tipo punto fijo con signo, con 7 bits para la parte entera y 25 bits para la parte decimal. La resolución de la parte entera es debido a que *Vout* puede llegar hasta el valor 48, el cual requiere 6 bits (`d48 = b110000`), y a que *Vdiode* toma valores negativos, utilizando un bit adicional para representar el signo en complemento a dos.

## Código HDL Resultante

El código generado quedará en la ruta `hdlsrc/nombre_modelo_HDL`, en formato `.sv`.

Si uno abre el archivo principal (que tendrá el nombre `nombre_modelo.sv`), se puede revisar la definición del módulo:

```v
module Boost_Converter
          (  input logic clk,
             input logic reset,
             input logic clk_enable,
             input logic [31:0] Pulse  /* ufix32_En27 */,
             input logic [31:0] Vin  /* ufix32_En27 */,
             output logic ce_out,
             output logic signed [31:0] Iind  /* sfix32_En25 */,
             output logic signed [31:0] Vdiode  /* sfix32_En25 */,
             output logic signed [31:0] Vout  /* sfix32_En25 */);
```

Esto permite saber cómo instanciar el módulo en el *top module* de un proyecto, lo cual se usará más adelante. Aquí también se puede obtener la información del tipo de dato preciso de cada puerto.



---
- [Volver a página principal](README.md)
- [Parte 3: Consideraciones de modelo Simulink](3-simulink.md)
- [Parte 5: Generación de modelo de verificación](5-hdlverifier.md)