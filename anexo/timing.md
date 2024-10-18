# Optimizaciones de timing mediante pipelining

HDL Coder provee métodos para fragmentar el camino crítico mediante pipelining, lo cual puede ayudar a solucionar problemas de requerimientos de timing no cumplidos.

> Es importante tomar en cuenta que estas son estimaciones basadas en el modelo de implementación, por lo que no son exactas a la implementación real. Por lo general, estas estimaciones son **pesimistas**, lo que quiere decir que la implementación real tendrá un camino crítico más pequeño que el estimado.

Como se mostró en el ejemplo del boost converter *sin* optimizaciones, el camino crítico tenía un periodo de **27.07 nanosegundos**.

En el menú de "Optimization" de HDL Coder, se encuentra la pestaña "Pipelining", la cual se ve de la siguiente manera:

![alt text](timing1.png)

Las opciones relevantes aquí son las siguientes:

- **Pipelining distribution priority:** </br>
La opción por defecto es "Numerical Integrity". La opción "Performance" priorizará la velocidad por sobre la exactitud.
- **Distributed pipelining:** </br>
Activar esta opción hará que se reduzca el camino crítico al agregar registros entre bloques de lógica combinacional.
- **Adaptive pipelining:** </br>
Hace modificaciones a la lógica del circuito, para insertar patrones de lógica combinacional y secuencial que son más eficientes en timing y área.

Normalmente, **adaptive pipelining** suele funcionar bien, pero si los problemas de timing son muy severos, entonces la combinación de estas 3 configuraciones entregan los mejores resultados.

Para el boost converter, de hecho, es necesario hacer los tres ajustes, y las configuraciones se terminan viendo de la siguiente manera:

![alt text](timing2.png)

Con esto, si se vuelve a generar la estimación de camino crítico, se obtendrá el siguiente periodo:

![alt text](timing3.png)

El periodo se reduce de **27.07** a **13.793** nanosegundos. Si bien técnicamente no se cumple que alcance los 10 nanosegundos que corresponden al periodo de reloj de la FPGA de BRAIn, como es una estimación *pesimista* y existe un grado de incertidumbre, esta reducción de más del 50% se puede considerar suficiente (de hecho, el boost converter con esta configuración no produce ningún error de timing en la implementación a BRAIn real).

Se ha tanteado que la incertidumbre de la estimación pesimista ronda entre el 30% y el 50%, lo que quiere decir que hasta un valor estimado de 15 nanosegundos se puede considerar viable el diseño. Si las opciones de optimización no logran disminuir el periodo del camino crítico a menos que esto, se debe considerar aumentar el periodo de muestreo del diseño.