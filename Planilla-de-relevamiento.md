# Sobre la planilla de carga

## Tabla de contenidos

1. [Objetivo](#)
1. [Funcionalidades](#)
1. [Arquitectura](#)

## Objetivo

1. Exportar la lista en formato CSV.
1. Facilitar el seguimiento de las publicaciones.
1. Agilizar el mantenimiento de la lista.

## Funcionalidades

### Herramienta de analisis y seguimiento

Permite centralizar el relevamiento que haga el usuario y ofrece un metodo para tipificar cada publicacion de sistematica.
Permite que el usuario pueda hacer un primer analisis y filtrado.

### Automatizar tareas

Al guardar el enlace de la publicación, se utilizan funciones de extraccion de datos web para rellenar automaticamente los datos de la planilla.

### Transformacion de los datos en una capa de mapa

Una vez ingresados todos los enlaces y completado la planilla (independientemente del modo), se genera automaticamente una nueva tabla de datos, que al ser descargada en formato '.CSV' puede cargarse en el mapa interactivo. Esto es util cuando el usuario tiene muchas publicaciones relevadas.

## Arquitectura

La planilla de carga se divide en 3 pestañas

### Problema
Uno de los grandes atractivos que tiene la planilla de carga es el rellenado automatico.
El prob
Debido a que en Sheets no es posible controlar la frecuencia de actualizacion de las funciones que utilizan una conexion a internet activa, fue n 

### Solucion

Las funciones de web scrapping se actualizan por 2 razones:
- Al modificarse cualquier celda que este vinculada.
- Cada 1 hora si el documento tiene una conexion a internet activa.

Es decir que, la actualizacion automatica precisa tener abierto el documento. Si queremos evitar este comportamiento, es preciso cerrar el documento.
Por este motivo, se decidio implementar estas funciones en un documento aparte, que permaneceria cerrado. 
La funcion se actualiza solo si el usuario agrega o edita un enlace en la planilla.


### Planilla de carga

### Modulo Extracción de datos



## 