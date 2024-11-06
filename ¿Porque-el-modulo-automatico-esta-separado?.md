## Descripción

La planilla de seguimiento esta pensada para, como su nombre indica, realizar un seguimiento de los alquileres que se relevan durante una busqueda de inmuebles.

Esta tarea suele consumir mucho tiempo, debido a que el usuario vigilar de manera periodica el estado de los alquileres relevados, para evitar tener en consideración a una publicación que haya finalizado. 

### Seguimiento en tiempo real

En la planilla de calculo de Google existen varias funcionalidades que permiten hacer esta tarea por nosotros, permitiendo no solo averiguar la disponibilidad sino ademas cargar los datos esenciales de cada publicación a nuestra planilla, como se puede ver a continuación:

<div align="center"><img src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/gif-carga-automatica.gif"></div>


## Problema
Uno de los grandes atractivos que tiene la planilla de carga es el **rellenado automatico**.
<br> <br> Y me encantaria que este implementado en el mismo documento.. pero para ofrecer esta funcionalidad es necesario utilizar funciones de **extraccion de datos**. 
<br> <br>  Muchos sitios **no permiten este tipo de acciones**, por lo que su uso indebido puede acarrear **consecuencias negativas sobre el usuario**, quien sin saberlo puede ser **banneado permanente** hasta enfrentar **acciones legales** por parte de la empresa del sitio.

### Consideraciones

* Es sabido que, hoy en dia, los usuarios no leen los acuerdos y terminos de uso, por lo que seria **negligente dejarlo librado al usuario**. Por lo que vamos a diseñar la herramienta pensando en un usuario que no conoce ni le importa conocer este tipo de detalles.
* Asi el usuario utilice esta herramienta **de manera incorrecta** en un sitio donde infringe el acuerdo y terminos de uso, la herramienta debe **"controlar el daño"** de manera tal que:
   * No impacte negativamente el **desempeño del servidor**.
   * No gaste recursos de manera **redundante y/o innecesarios**. 
* El peligro de la **frecuencia de actualizacion automatica**.

<br>


La frecuencia de actualizacion seria la **causa más conflictiva** en tanto que, por cada hora que se deja abierto el documento, al actualizarse **volveria a hacer el llamado al sitio web**. <br> <br>
No sucede nada con tener algunos enlaces, sin embargo, a medida se carguen mas enlaces en la planilla, el peligro aumenta. <br> <br>Por ejemplo, si se agregan  100 enlaces y cada formula hace 3 llamados, por cada hora que se deje el documento abierto, el servidor **recibiria 300 llamados a la vez**. Y eso puede ser identificado como un abuso al sistema.
<br><br> Multiplicado por la cantidad de usuarios que utilicen la herramienta, un mal uso de esta herramienta podria poner en serios problemas al sitio web.

## Solucion

Para responder a las consideraciones anteriormente mencionadas, basta con: <br>
1. **Separar el documento** en dos partes. Como precisa ser conectado voluntariamente por el usuario, se reduce la cantidad de usuarios que utilizarian esta funcion accidentalmente.
1. **Limitar la capacidad de carga** de la planilla (el numero maximo de filas).
1. **Reducir la cantidad de "llamados"** que hagan estas funciones (usar multiples queries por funcion).
1. Controlar la **frecuencia de actualizacion**.


### 1. Separar el documento: 

Si bien separar el documento es un "deal-braker" para muchos usuarios, lamentablemente al dia de hoy no existe una manera para desactivar de manera nativa en la planilla de calculo de Google (Excel lo permite, pero no es de uso gratuito). <br> <br>

Sin embargo, al analizar el funcionamiento de esta clase de formulas, fue posible desarrollar una solución:

