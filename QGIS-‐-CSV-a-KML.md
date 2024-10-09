Este es un metodo valido y muy sencillo para trabajar, simplemente no sirve para este proyecto en particular porque el software QGIS no reconoce colecciones de poligonos*, lo que provoca que se pierdan datos en el proceso (en este caso, el barrio Retiro).
Se puede resolver como gisdude en este [articulo](https://gis.stackexchange.com/questions/238354/qgis-does-not-show-the-geometry-collection-polygons-from-json-file), pero el objetivo en este proyecto es encontrar un metodo fácil y sencillo de seguir.

## TOC
1. [Sobre el metodo](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Convertir-CSV-a-KML-(QGIS)#sobre-el-metodo)
2. [Resumen](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/QGIS-%E2%80%90-CSV-a-KML-(Deprecado)#resumen)
3. [Requerimientos](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/QGIS-%E2%80%90-CSV-a-KML-(Deprecado)#requerimientos)
4. [Instrucciones](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/QGIS-%E2%80%90-CSV-a-KML-(Deprecado)#instrucciones)

## Sobre el metodo

* **Titulo:** Guía para convertir datasets (.CSV) a capas de mapa (.KML) usando el software QGIS
* **Descripción general:**
* **Fuentes:**
   - [Importing spreadsheets or CSV files](https://web.archive.org/web/20190102120501/http://www.qgistutorials.com/en/docs/importing_spreadsheets_csv.html) by Ujaval Gandhi
   - [Solution #1](https://www.youtube.com/watch?v=qthItOmOmQw) by Roel Van de Paar

## Resumen

### Descripcion

Transformar las tablas de datos de BA DATA almacenados en un formato tabular (CSV) a un formato visualizable en aplicaciones como Google Earth o My Maps (KML), de manera tal que se pueda graficar los datos como capas de mapa.

### Objetivos

1. Transformar los datos de la tabla al formato KML
2. Sin perdida de datos
3. Autocontenido; que no sea necesario complementarlo con otras tecnicas.

## Requerimientos

1. QGIS Software.
2. Tabla de datos.

### 1) QGIS

1. Descargar instalador de la [pagina oficial](https://www.qgis.org/download/).
2. Seguir los pasos de instalación.

### 2) Materiales

1. Descargar un dataset para convertir. En esta guia estaremos utilizando la tabla de datos 'hurto_automotor_2023'. Podés descargarla desde ['aqui'](https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/datasets/seguridad/hurto_automotor_2023.csv).

## Instrucciones

### Paso 1

Abrir el administrador de fuentes de datos.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_1-min.png">

<br> <hr>

### Paso 2

1. En menú lateral, elegir la opcion `Texto delimitado`
2. Buscar y seleccionar el archivo que corresponda.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_2-min.png">

<br>

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_3-min.png">

<br><hr>

### Paso 3

1. En la seccion `Formato de archivo`, seleccionar la opción `csv`.
2. En la sección `Definición de Geometría`, seleccionar la opcion `Texto Bien Conocido (WKT)`.
3. En la misma sección, en `Campo de Gemotría` seleccionar la columna donde se encuentre este dato (en este caso es `wkt`) y seleccionar el tipo de geometría como `Polígono`. 
4. En `SRC de la geometría`, elegir la opción `Default CRS`.
5. Aceptar el cuadro de dialogo apretando en el botón `Añadir`.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_4-min.png">

<br> <hr>

### Paso 4

Al cerrarse la anterior ventana, se creara una nueva capa en el proyecto.

1. Abre el menú contextual (botón derecho del mouse) y ve a la opcion `exportar > Guardar objetos como ...` 

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_5-min.png">

<br><hr> 

### Paso 5

1. Elije el formato `Keyhole Markup Languague [KML]`
2. Selecciona una ubicacion y el nombre para la capa de mapa.

<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Paso_7-min.png">

<br><hr>

## Resultado

Como se puede observar, falta el barrio **Recoleta**.
<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-conversion-resultado-min.png">

### Conclusiones

Esta perdida de datos ocurre porque, como dijimos al principio, el software QGIS no es puede procesar colecciones de geometrias en una misma celda ([fuente](https://gis.stackexchange.com/questions/238354/qgis-does-not-show-the-geometry-collection-polygons-from-json-file)).

En la siguiente imagen pueden ver, en la ventana del paso 3, que falta la fila correspondiente a Recoleta. A la derecha, pueden ver el como en la fila de este barrio, el geodato es diferente a los demas:
 
<img align="center" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/QGIS-Comparacion-min.png">

### Preguntas frecuentes

#### ¿Se puede resolver?

Si. De hecho el usuario gisdude responde con una [solución](https://gis.stackexchange.com/a/238357) que no se explora en esta guia. El script que propone es el siguiente:

```
with open(json_file, 'r') as data_file:
    data = json.load(data_file)
    for feature in data['features']:
        for geometry in feature['geometry']['geometries']:
            if geometry['type'] == "Polygon":
                polygon = geometry['coordinates']
```

#### ¿Porque esta deprecado?

Porque no cumple con los [objetivos 2 y 3](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/QGIS-%E2%80%90-CSV-a-KML-(Deprecado)#objetivos) que se persiguen en este proyecto.
La idea es que la tecnica a utilizar sea lo mas sencilla posible, asi sea que requiera conocimientos de programación o no.

#### ¿Por que lo documentaste?

Porque quitando las preferencias de este proyecto, es una tecnica completamente valida y que sigue siendo vigente al dia de la fecha. 

Ventajas:
- No code (No hace falta saber programar).
- Es gratuito y open source. 
- Permite exportar multitud de formatos.