# Flasheo de memoria de FPGA de BRAIn

Para flashear el bitstream recientemente generado, se requiere el [Cable Programador JTAG-HS2](https://digilent.com/shop/jtag-hs2-programming-cable/) conectado al puerto "FPGA JTAG" de la tarjeta BRAIn.

\<foto\>

Luego, se deben seguir los siguientes pasos:

1. En Vivado, abrir el Hardware Manager y, con la BRAIn encendida, conectarse al JTAG de la tarjeta.
1. Ir a `Tools > Generate Memory Configuration File...`
1. En "Memory Part", seleccionar el modelo `s25fl128l-spi-x1_x2_x4`.
1. En "Filename", asignar nombre al archivo MCS que se generará.
1. Bajo "Options", activar la opción "Load bitstream files" y seleccionar el bitstream generado, con opción de interfaz en `SPIx1`, y hacer click en OK.
1. En la ventana Hardware, hacer click derecho sobre la FPGA (`xc7a35t_0`) y seleccionar `Add Configuration Memory Device...`.
1. Nuevamente seleccionar el modelo `s25fl128l-spi-x1_x2_x4` y Vivado preguntará si se desea programar el dispositivo. Seleccionar OK.
1. En "Configuration file", seleccionar el archivo `.mcs` generado en el paso 5, y seleccionar OK.

Vivado empezará a programar el dispositivo y BRAIn quedará con el nuevo firmware cargado en su memoria cada vez que se encienda.