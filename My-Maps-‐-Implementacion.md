# Sobre Google My Maps

## Tabla de contenidos

1. [Sobre la herramienta](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/My-Maps-%E2%80%90-Implementacion#sobre-la-herramienta)
1. [Razones de uso](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/My-Maps-%E2%80%90-Implementacion#razones-de-uso)
1. [Desafios tecnicos](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/My-Maps-%E2%80%90-Implementacion#desafios-tecnicos)

## Sobre la herramienta

Es una **herramienta gratuita** de Google que te permite crear y **personalizar** tus propios mapas.

### ¿Qué se puede hacer con My Maps?

* **Crear mapas personalizados:** Dibuja tus propias rutas, marca lugares importantes y agrega notas.
* **Colaborar con otros:** Invita a amigos, familiares o colegas a editar y ver tus mapas.
* **Compartir tus mapas:** Publica tus mapas para que otros puedan acceder a ellos.
* **Utilizar capas:** Organiza tu información en diferentes capas para mantener tu mapa claro y fácil de entender.
* **Agregar fotos y videos:** Enriquéce tus mapas con imágenes y videos.

### ¿Para qué sirve?

* **Planificar viajes:** Crea mapas detallados de tus próximas vacaciones o viajes de negocios.
* **Explorar ciudades:** Descubre nuevos lugares y crea itinerarios personalizados.
* **Compartir rutas:** Comparte rutas de senderismo, ciclismo o cualquier otra actividad al aire libre.
* **Uso empresarial:** Crea mapas para presentaciones, análisis de mercado o gestión de proyectos.

## Razones de uso

* Es una herramienta **gratuita**.
* El archivo puede ser **compartido facilmente**.
* Es **muy fácil de usar**, al menos comparado a Google Earth.
* La GUI es bastante **similar a Google Maps**.

## Desafios tecnicos

### Limitaciones

* Cada capa es independiente entre sí.
* No se pueden modificar los nombres de las columnas, ni cambiar el orden de las mismas.
* No permite interrelacionar datos; solo permite graficar geometrías (puntos, polígonos y rutas), etiquetas e identificar grupos de datos por color.
* Tiene un límite total de 50.000 puntos.

### Alternativas

* A partir de los datasets de BA data, generar tablas de datos con los insights que se quieren visualizar.
* Organizar las columnas tablas de datos con el orden que se espera obtener en la interface gráfica.
* Evitar utilizar capas con geodatos formato WKT (Polígonos, ya que consumen muchos puntos).
