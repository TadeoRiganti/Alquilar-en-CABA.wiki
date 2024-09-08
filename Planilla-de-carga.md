# Sobre la planilla de carga

Es una planilla que sirve para cargar todos los enlaces de las publicaciones que haya relevado el usuario y las procesa para generar una tabla de datos con formato .CSV que puede ser importada luego como una capa de mapa. 
De esta manera, el usuario **evita tener que cargar manualmente cada marcador** en el mapa. 

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/prev-planilla-relevamiento1.png">


## Tabla de contenidos

1. [Objetivo](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Planilla-de-carga#objetivo)
1. [Funcionalidades](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Planilla-de-carga#funcionalidades)
1. [Arquitectura](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Planilla-de-carga#arquitectura)

## Objetivo

1. **Exportar** la lista en formato **CSV**.
1. **Facilitar el seguimiento** de las publicaciones.
1. **Agilizar el mantenimiento** de la lista.

## Funcionalidades

### Herramienta de analisis y seguimiento

Permite **centralizar** el relevamiento que haga el usuario y ofrece un metodo para tipificar cada publicacion de sistematica.
Permite que el usuario pueda hacer un primer analisis y filtrado.
<br><br>  

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/clip-planilla-completa.png">
<br><br>


### Transformacion de los datos en una capa de mapa

Una vez ingresados todos los enlaces y completado la planilla, se genera automaticamente una nueva tabla de datos que al ser descargada en formato '.CSV' puede **cargar en el mapa interactivo**. Esto es util cuando el usuario tiene muchas publicaciones relevadas.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Infografias/infografia-relacion-tabla-mapa.png">


### Automatizar tareas

Al guardar el enlace de la publicación, se utilizan funciones de extraccion de datos web para **rellenar automaticamente** los datos de la planilla.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/gif-carga-automatica.gif">



## Arquitectura

La planilla de carga se divide en 3 pestañas:
1. Planilla de carga
1. Relevamiento
1. Modulo extraccion de datos

### Planilla de carga
Transforma automaticamente los datos del relevamiento de manera tal que, tras ser exportada en formato .CSV, pueda implementarse en el mapa interactivo:
**Agrega todas las direcciones** de los alquileres relevados.
Provee una **descripcion breve** sobre el aviso publicado.

### Relevamiento de alquileres
Es una planilla que permite **almacenar los enlaces de las publicaciones** que tenga vistas el usuario y ofrece un sistema para tipificarlas. 

### Modulo de extraccion de datos
En esta pagina se puede conectar el modulo que permite **automatizar la carga de datos**.

#### Problema
Uno de los grandes atractivos que tiene la planilla de carga es el **rellenado automatico**.
El problema es que, para ofrecer esta funcionalidad es necesario utilizar funciones de **extraccion de datos**. 
Muchos sitios **no permiten este tipo de acciones**, por lo que su uso indebido puede acarrear **consecuencias negativas sobre el usuario**, quien sin saberlo puede ser **banneado permanente** hasta enfrentar **acciones legales** por parte de la empresa del sitio.

#### Consideraciones

1. Es sabido que, hoy en dia, los usuarios no leen los acuerdos y terminos de uso, por lo que seria **negligente dejarlo librado al usuario**. Por lo que vamos a diseñar la herramienta pensando en un usuario que no conoce ni le importa conocer este tipo de detalles.
1. Asi el usuario utilice esta herramienta **de manera incorrecta** en un sitio donde infringe el acuerdo y terminos de uso, la herramienta debe **"controlar el daño"** de manera tal que:
   * No impacte negativamente el **desempeño del servidor**.
   * No gaste recursos de manera **redundante y/o innecesarios**.
 

#### Solucion

Para responder a las consideraciones anteriormente mencionadas, basta con:
1. **Separar el documento** en dos partes. Como precisa ser conectado voluntariamente por el usuario, se reduce la cantidad de usuarios que utilizarian esta funcion accidentalmente.
1. **Limitar la capacidad de carga** de la planilla (el numero maximo de filas).
1. **Reducir la cantidad de "llamados"** que hagan estas funciones (usar multiples queries por funcion).
1. Controlar la **frecuencia de actualizacion**.

Este ultimo aspecto no es tan sencillo de resolver, por lo que vamos a ampliar un poco más de informacion al respecto:

Las funciones de web scrapping se actualizan por 2 razones:
- **Al modificarse** cualquier celda que este vinculada 👍.
- Cada 1 hora si el documento tiene una **conexion a internet activa** 👎.

Es decir que la actualizacion automatica precisa tener *abierto* el documento. Si queremos evitar este comportamiento, es preciso **mantener cerrado** el documento.
Por este motivo, se decidio implementar estas funciones en un documento aparte, que permaneceria cerrado **durante toda la experiencia de uso**. 
De esta manera, la funcion se actualiza **solo si el usuario agrega o edita un enlace** en la planilla. 
