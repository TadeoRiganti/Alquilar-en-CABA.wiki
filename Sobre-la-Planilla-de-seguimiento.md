## Descripción

Es una planilla que sirve en principio para centralizar el relevamiento de alquileres y cuenta con herramientas para tipificar cada publicación con datos clave, de manera que el usuario pueda crear una vista de filtro y reducir la lista. 

<br>

<div align="center"><img width="720px" alt="Previsualizacion de la planilla en una tableta." src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/prev-planilla-relevamiento1.png"></div>

<br>

Cuenta además con un modulo de exportación que sirve para generar una capa de mapa que muestre una descripción más sofisticada de los datos clave de cada inmueble.  

<div align="center"><img width="720px" alt="Infografia que ilustra la conexión entre la planilla y el mapa interactivo " src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/Infografia-planilla-mapa.png"></div>

<br>

De esta manera, se mejora la experiencia de uso y además el usuario se **evita tener que cargar estos datos de manera manual** por cada marcador de la lista.

<div align="center"><img width="720px" alt="Captura de pantalla del mensaje que se obtiene" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/clip-mensaje-flotante.png"></div>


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