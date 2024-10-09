En esta pagina encontrarás información sobre esta herramienta; para que sirve, como se relaciona con el mapa interactivo y una breve introducción a sus partes.

## Tabla de contenidos

1. [Descripcion](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sobre-la-Planilla-de-seguimiento#descripci%C3%B3n)
2. [Arqutectura](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sobre-la-Planilla-de-seguimiento#arquitectura)
   - [Relevamiento alquileres](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sobre-la-Planilla-de-seguimiento#relevamiento-de-alquileres)
   - [Lista de alquileres](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sobre-la-Planilla-de-seguimiento#lista-de-alquileres)
   - [Configurar carga automatica](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sobre-la-Planilla-de-seguimiento#configurar-carga-automatica)

<hr>

<br>

## Descripción

Es una planilla que sirve en principio para centralizar el relevamiento de alquileres y cuenta con herramientas para tipificar cada publicación con datos clave, de manera que el usuario pueda crear una vista de filtro y reducir la lista. 

<br>

<div align="center"><img width="720px" alt="Previsualizacion de la planilla en una tableta." src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/prev-planilla-relevamiento1.png"></div>

<br>

Cuenta además con un modulo de exportación que sirve para generar una capa de mapa que muestre una descripción más sofisticada de los datos clave de cada inmueble.  

<div align="center"><img width="720px" alt="Infografia que ilustra la conexión entre la planilla y el mapa interactivo " src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/Infografia-planilla-mapa.png"></div>

<br>

De esta manera, se mejora la experiencia de uso y además el usuario se **evita tener que cargar estos datos de manera manual** por cada marcador de la lista.

<div align="center"><img width="360px" alt="Captura de pantalla del mensaje que se obtiene" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/clip-mensaje-flotante.png"></div>

<hr>

<br>

## Arquitectura

Esta herramienta se divide en 3 pestañas:
1. Relevamiento de alquileres.
1. Exportación capa de mapa.
1. Configurar carga automatica.

<br>

### Relevamiento de alquileres

Permite **centralizar** el relevamiento que haga el usuario y ofrece un metodo para tipificar cada publicacion de sistematica. <br>
Permite que el usuario pueda hacer un primer analisis y filtrado.

<br>

<div align="center"><img alt="" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/clip-planilla-completa.png"></div>

<br>

### Lista de alquileres

Una vez completada la planilla de `Relevamiento de alquileres`, esta pestaña transforma automaticamente los datos para generar una nueva tabla, la cual al ser importada en el mapa interactivo mejora la descripción de cada marcador con datos clave.

<div align="center"><img width="720px" alt="Captura de pantalla del modulo de exportación" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/planilla_seguimiento-exportar_lista.png"></div>

<br>

- Agrega todas las **direcciones** de los alquileres relevados.
- Provee una **descripcion breve** sobre el aviso publicado:
    - Precio
    - Area
    - Titulo de la publicación
    - Enlace de la publicación.

<br>

<div align="center"><img width="720px" alt="Previsualización de la ventana emergente" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/prev-mapa-interactivo.png"></div>

<br>

### Configurar carga automatica

En esta pagina se puede conectar el modulo que permite **automatizar la carga de datos**. 

<br>

Esta funcionalidad se encuentra inicialmente desarticulada por [varios motivos](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#modulo-de-extraccion-de-datos). 

Aunque esta desarrollada de una manera que [minimiza y limita las consecuencias de mal uso](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/%C2%BFPorque-el-modulo-automatico-esta-separado%3F#solucion), esta separada para evitar el uso negligente por parte del usuario.

Como ultimo obstaculo, para que funcione se debe leer y aceptar una serie de condiciones de uso, como se puede ver en la siguiente imagen:

<br>

<div align="center"><img width="720px" alt="Captura de pantalla del modulo de configuración" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/planilla_seguimiento-config.gif"></div>

<br>

Una vez [conectado el modulo](#) y activado en esta pestaña, se habilita la planilla extraiga los datos sobre el inmueble **de manera automatica**.
 <br> Es decir que con solo cargar el enlace, la planilla se carga sola:  

<br>

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/gif-carga-automatica.gif">
