# Guía para trabajar con un entorno virtual (en Windows)

Para más informacion o alternativas, consulta la [documentacion oficial](https://docs.python.org/es/3.8/library/venv.html). <br>
Opcionalmente, podés realizar el [tutorial oficial](https://docs.python.org/es/3/tutorial/venv.html). <br>

## Instrucciones

### 1. Crear el entorno

#### 1.1. Pocisionar el directorio

Dirigirse a la carpeta donde querés crear el entorno virtual. En esta guia, lo crearemos en la carpeta donde hayamos clonado el repositorio:
``` 
cd 'C:\Users\Tu-usuario\repos\Alquilar-en-CABA'
``` 
- agregar imagen comando

#### 1.2. Crear el entorno virtual

Ejecutar el comando `python -m venv` seguido con el nombre que quieras darle al entorno virtual. 
``` 
python -m venv 'script-csv-kml'
```
- agregar imagen comando

Vas a notar que tarda unos momentos, es normal. Cuando aparezca una nueva linea de código, significara que el proceso habrá terminado.
Este es el resultado:
- agregar imagen resultado

<br>

### 2. Activar el entorno 

Siempre que querramos usar el script, debemos activar el entorno. Una vez activado, el script se ejecutara utilizando solo las dependencias que se hayan o quieran instalar.  

#### 2.1. Pocisionarse en Scripts

Para ello, dirigite al directorio `Scripts` dentro del nuevo entorno.
``` 
cd 'script-csv-kml\Scripts'
```
- agregar imagen comando

#### 2.2. Ejecutar comando

Luego simplemente ejecuta el comando `activate`.

- agregar imagen comando

Podés ver que esta activado porque en la linea de comando aparece el nombre del entorno entre parentesis:

- agregar imagen resultado 

*Todas las librerias que se instalen mientras el entorno este activado, se almacenaran en este directorio.*

<br>

### **3. Instalación de dependencias**

#### 3.0. Instalar requerimientos

Si existe en el repositorio el archivo `requirements.txt`, ejecutar el siguiente comando:

```
pip install -r requirements.txt
```
- agregar imagen comando

Si existe, tras unos instantes iniciara un proceso de instalacion. Espera a que termine.
- agregar imagen resultado

Si no hay errores, continua al paso 4.

<br>

Pero, en el caso de saliera un error al final (marcado en color rojo), significa que este archivo no existe.
- agregar imagen resultado

De ser ese el caso continua con los pasos siguientes pasos:

#### 3.1. Instalar modulos

Ejecutar el comando `pip install pandas geopandas fiona shapely`

- agregar imagen comando

Unos instantes despues comenzara a descargar todas las librerias. Esperar a que termine:
- agregar imagen resultado

#### 3.2. Guardar requerimientos

Crear un documento que especifique las librerias requeridas del proyecto; el famoso `requirements.txt`\*\*\*. 
Simplemente ejecuta el comando 

```
pip freeze > requirements.txt
```
- agregar imagen comando 

Una vez ejecutado veras que ha aparecido el documento:
- agregar imagen resultado  

Si lo abres ahora, veras que esta en blanco; todavia no hemos instalado nada.
Eso lo haremos en el siguiente paso.

<br>

### **4. Desactivar entorno** <br>
Una vez termine de descargar, desactiva el entorno escribiendo el comando `deactivate`.
- agregar imagen comando

Notaras que esta desactivado porque en la nueva linea ya no aparece el nombre del entorno entre parentesis:
- agregar imagen resultado
  
<br>

### **Notas:** <br>
\*\*\*) El archivo `requirements.txt` permite que tus colegas puedan realizar el siguiente paso de manera automatica, usando el comando `pip install -r requirements.txt`
