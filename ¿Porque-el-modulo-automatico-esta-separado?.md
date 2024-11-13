## Tabla de contenidos

1. [Descripción](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#descripci%C3%B3n)
   1. [Sobre el seguimiento en tiempo real](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#sobre-el-seguimiento-en-tiempo-real)
1. [Problema](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#problema)
   1. [Consideraciones](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#consideraciones)
1. [Solución](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#solucion)
   1. [Separar el documento](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#1-separar-el-documento)
   1. [Limitar la capacidad de carga](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#2-limitar-la-capacidad-de-carga)
   1. [Reducir la cantidad de llamados al servidor](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#3-reducir-la-cantidad-de-llamados)
   1. [Controlar la frecuencia de actualización](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#4-controlar-la-frecuencia-de-actualizacion)

<hr>

## Descripción

La planilla de seguimiento esta pensada para, como su nombre indica, realizar un seguimiento de los alquileres que se relevan durante una busqueda de inmuebles.

Esta tarea suele consumir mucho tiempo, debido a que el usuario vigilar de manera periodica el estado de los alquileres relevados, para evitar tener en consideración a una publicación que haya finalizado. 

<br>

### Sobre el seguimiento en tiempo real

En la planilla de calculo de Google existen varias funcionalidades que permiten hacer esta tarea por nosotros, permitiendo no solo averiguar la disponibilidad sino ademas cargar los datos esenciales de cada publicación a nuestra planilla, como se puede ver a continuación:

<div align="center"><img src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/gif-carga-automatica.gif"></div>

<br>

## Problema
Uno de los grandes atractivos que tiene la planilla de carga es el **rellenado automatico**.
<br> <br> Y me encantaria que este implementado en el mismo documento.. pero para ofrecer esta funcionalidad es necesario utilizar funciones de **extraccion de datos**. 
<br> <br>  Muchos sitios **no permiten este tipo de acciones**, por lo que su uso indebido puede acarrear **consecuencias negativas sobre el usuario**, quien sin saberlo puede ser **banneado permanente** hasta enfrentar **acciones legales** por parte de la empresa del sitio.

<br>

### Consideraciones

* Es sabido que, hoy en dia, los usuarios no leen los acuerdos y terminos de uso, por lo que seria **negligente dejarlo librado al usuario**. Por lo que vamos a diseñar la herramienta pensando en un usuario que no conoce ni le importa conocer este tipo de detalles.
* Asi el usuario utilice esta herramienta **de manera incorrecta** en un sitio donde infringe el acuerdo y terminos de uso, la herramienta debe **"controlar el daño"** de manera tal que:
   * No impacte negativamente el **desempeño del servidor**.
   * No gaste recursos de manera **redundante y/o innecesarios**. 
* El peligro de la **frecuencia de actualizacion automatica**.

<br>

Las funciones de web scrapping se actualizan por 2 razones:
- **Al modificarse** cualquier celda que este vinculada 👍.
- Cada 1 hora si el documento tiene una **conexion a internet activa** 👎. 

La frecuencia de actualizacion seria la **causa más conflictiva** en tanto que, por cada hora que se deja abierto el documento, al actualizarse **volveria a hacer el llamado al sitio web**. <br> 
No sucede nada con tener algunos enlaces, sin embargo, a medida se carguen mas enlaces en la planilla, el peligro aumenta. <br> Por ejemplo, si se agregan  100 enlaces y cada formula hace 3 llamados, por cada hora que se deje el documento abierto, el servidor **recibiria 300 llamados a la vez**. Y eso puede ser identificado como un abuso al sistema.
<br> Multiplicado por la cantidad de usuarios que utilicen la herramienta, un mal uso de esta herramienta podria poner en serios problemas al sitio web.

<br>

## Solucion

Para responder a las consideraciones anteriormente mencionadas, basta con: <br>
1. **Separar el documento** en dos partes. Como precisa ser conectado voluntariamente por el usuario, se reduce la cantidad de usuarios que utilizarian esta funcion accidentalmente.
1. **Limitar la capacidad de carga** de la planilla (el numero maximo de filas).
1. **Reducir la cantidad de "llamados"** que hagan estas funciones (usar multiples queries por funcion).
1. Controlar la **frecuencia de actualizacion**.

### 1. Separar el documento: 

La actualizacion automatica precisa tener *abierto* el documento. Si queremos evitar este comportamiento, es preciso **mantener cerrado** el documento.
Por este motivo, se decidio implementar estas funciones en un documento aparte, que permaneceria cerrado **durante toda la experiencia de uso**. 
De esta manera, la funcion se actualiza **solo si el usuario agrega o edita un enlace** en la planilla.

Si bien separar el documento es un "deal-braker" para muchos usuarios, lamentablemente al dia de hoy no existe una manera para desactivar de manera nativa en la planilla de calculo de Google (Excel lo permite, pero no es de uso gratuito). <br> <br>

### 2. Limitar la capacidad de carga:

Literalmente, se limito la cantidad a **100 filas** en la planilla de seguimiento. El usuario puede agregar más filas, pero tiene que controlar que todo funcione adecuadamente, dificultando que finalmente lo haga.

### 3. Reducir la cantidad de llamados:

La funcion XPATH normalmente permite utilizar un solo XPATH por llamado.
```
=XPATH(enlace_publicacion, "XPATH")
```
Sin embargo, aunque no esta documentado, es posible concatenar multiples XPATH en un solo llamado, utilizando el caracter `|`:
```
=XPATH(enlace_publicacion, "XPATH_1|XPATH_2|XPATH_3|etc")
```

De esta manera se redujo la cantidad de llamados a **2 por publicacion**:
* Un llamado para recuperar **datos clave** (Titulo, Descripción, Direccion, Precios, Area cubierta).
* Otro llamado para averiguar la **disponibilidad de la publicación**.

Podria utilizarse un tercer llamado para recuperar datos secundarios pero decidi posponerlo para una segunda iteracion, más adelante cuando haga una investigacion de usuarios. <br>
Por el momento los usuarios deberian completar esta informacion de manera manual.

### 4. Controlar la frecuencia de actualizacion:

Como las funcionalidades de extraccion estan desarrolladas en un documento aparte, que permanece cerrado, esta funcionalidad esta virtualmente desactivada. <br>
Al estar cerrado no tiene una conexion activa a internet, por lo que solamente se actualiza si el usuario modifica el enlace de la publicacion.
<br> Esto significa que, si el usuario no toca el enlace, el llamado se hace una sola vez por fila.