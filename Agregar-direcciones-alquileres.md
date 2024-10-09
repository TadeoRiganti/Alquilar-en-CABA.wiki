En esta pagina vamos a listar distintos metodos para agregar direcciones al mapa.
Vamos a listar desde la tecnica más sencilla hasta la planilla de seguimiento.

## Metodos

### Carga manual

La manera más sencilla es utilizando la barra de búsqueda que ofrece Google My Maps.
Es una opción util si tenes una lista muy corta, asi como tambien en el caso de necesitar agregar una direccion adicional. 

<br>

<div align="center"><img width="720px" alt="Vista del mapa de la ciudad vacio. En color rojo se resalta la ubicacion de la barra de búsqueda." src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/agregar_alquileres_metodo_1-2.png"></div>

<br>

Con la capa de `Relevamiento de alquileres` seleccionada, haz click en el botón con el icono ` + `.

<br>

<div align="center"><img width="720px" alt="Vista del mapa de la ciudad. En color rojo se resalta la ubicacion del boton para agregar la dirección." src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/agregar_alquileres_metodo_1-4.png"></div>

<br>

Habras de repetir estos 2 pasos una dirección por vez, hasta completar tu lista.

<br>

<div align="center"><img width="720px" alt="Vista del mapa de la ciudad. En el menu izquierdo se ve la nueva direccion en la capa 'Relevamiento de alquileres'." src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/Wiki/Guides/agregar_alquileres_metodo_1-5.png"></div>

<br>

Como se puede ver, no ofrece mucha más información, por lo que cualquier dato relacionado a la publicación deberia ser agregado también de manera manual.
Por eso es mejor usar cualquiera de los metodos siguientes.

<br>

<hr>

<br>

### Importar con un documento CSV

En caso de tener más de 10 direcciones, se aconseja realizar la carga usando una planilla de calculos (Excel, Google Sheets, Libre Office, etc).
Si no tenes una lista con la cual seguir estos pasos, podés usar una [copia de la lista](https://docs.google.com/spreadsheets/d/1-bVgAMzQtZID9GEgxRCA7EY8F1wnuT_CeEOOLYTrBXI/copy) utilizada en esta guia.

1. En una planilla de calculo, listar en 2 columnas los enlaces y las direcciones de los alquileres. Se recomienda agregar el enlace para poder visitar el anuncio desde el mapa. 

<div align="center"><img width="720px" alt="Una lista de datos en una planilla de calculo. El nombre del campo de la primer columna se llama 'publicación_alquiler' y el segundo campo 'direccion'. " src="#"></div> <br>

2. Exportar documento en formato `.CSV`.

<div align="center"><img width="720px" alt="Camino del cursor para acceder a la opción de exportación. " src="#"></div> <br>

3. Abrir el mapa interactivo, agregar una nueva capa y en la opción `Importar` abrir el documento recientemente descargado.

<div align="center"><img width="720px" alt="Camino del cursor para acceder a la opción de importación. " src="#"></div> <br>

4. Aparecera una ventana emergente consultando por la columna con las direcciones. <br>
Marca la casilla que corresponda. Si usaste la lista de esta guia, deberás marcar la casilla `Direccion`.

<div align="center"><img width="720px" alt="Captura de pantalla de la ventana emergente." src="#"></div> <br>

5. Aparecera otra ventana emergente consultando cual deberia ser la columna a utilizar como `Titulo`. <br>
Marca la casilla que corresponda. Si usaste la lista de esta guia, deberás marcar la casilla `Publicacion`.

<div align="center"><img width="720px" alt="Captura de pantalla de la ventana emergente." src="#"></div> <br>

Listo! Luego de una pequeña espera, se cargaran todas las ubicaciones. <br>
Opcionalmente podés [cambiar el estilo de los pines](#) como creas más conveniente.

Si seleccionas cualquiera de los pines, se abrira una ventanita emergente con los datos del elemento de tu lista. En este caso se visualizaia el enlace de la publicación seguido por el dato de la dirección.

<div align="center"><img width="720px" alt="Captura de pantalla de los datos del pin seleccionado" src="#"></div> <br>

<br>

<hr>

<br>

### Planilla de seguimiento

Como habras notado en el anterior metodo, todos los datos que esten en la hoja de calculos seran mostrados en la ventanita. <br>
Con un poco de ingenio es posible crear una descripción personalizada:

<div align="center"><img width="360px" alt="Diseño de la ventanita generado por la planilla de seguimiento" src="https://github.com/TadeoRiganti/Alquilar-en-CABA/blob/main/kit-de-prensa/Cliparts/clip-mensaje-flotante.png"></div>

<br>

...

