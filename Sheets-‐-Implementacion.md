# Sobre Google Sheets (Hojas de calculo) 

## Tabla de contenidos

* [Sobre la herramienta](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sheets-%E2%80%90-Implementacion#sobre-la-herramienta)
* [Razones de uso](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sheets-%E2%80%90-Implementacion#razones-de-uso)
* [Desafios tecnicos](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Sheets-%E2%80%90-Implementacion#desafios-tecnicos)

## Sobre la herramienta

es una herramienta en línea que te permite crear y editar hojas de cálculo de forma sencilla y colaborativa. Es como tener un Excel en la nube, pero con la ventaja de poder trabajar en tus hojas de cálculo desde cualquier dispositivo con conexión a internet.

### ¿Qué se puede hacer con Google Sheets?

* **Crear hojas de cálculo:** Diseña tablas con filas y columnas para organizar tus datos.
* **Introducir datos:** Escribe texto, números, fórmulas y funciones.
* **Dar formato:** Personaliza el aspecto de tus hojas de cálculo con diferentes fuentes, colores y estilos.
* **Crear gráficos:** Visualiza tus datos de forma clara y concisa.
* **Colaborar con otros:** Trabaja en tiempo real con otras personas en la misma hoja de cálculo.
* **Compartir tus hojas:** Envía tus hojas de cálculo por correo electrónico o compártelas en línea.

### ¿Para qué sirve?

* **Organizar datos:** Gestiona listas de contactos, presupuestos, facturas, inventarios y mucho más.
* **Hacer cálculos:** Realiza operaciones matemáticas simples y complejas utilizando fórmulas.
* **Analizar datos:** Identifica tendencias y patrones en tus datos con gráficos y funciones.
* **Colaborar en proyectos:** Trabaja en equipo en hojas de cálculo compartidas.
* **Crear formularios:** Crea encuestas y recopila datos de forma sencilla.

## Razones de uso

* Es una herramienta **gratuita**.
* El archivo puede ser **compartido facilmente**.
* Se necesitan **conocimientos basicos** para usarlo.
* Permite exportar documentos a **formato CSV**.
* Ofrece la **función QUERY**.
* Ofrece **funciones de Web Scrapping** basico (IMPORTXML entre otras).

## Desafios tecnicos

### Limitaciones

* Al usarse como una planilla de carga manual, el usuario puede "romper" la planilla sin querer.
* Las funciones de web scrapping se actualizan automaticamente cada una hora. **No es posible cambiar la frecuencia ni pausarlo indefinidamente**. Si los usuarios no son responsables con el uso de la herramienta, pueden afectar el servidor y por ende ser bloqueados o enfrentar juicio. 

### Alternativas

* **Proteger las celdas** con un cuadro de advertencia para evitar modificar algo por error (pero que permita su edicion intencional).
* Implementar esta funcionalidad como un **modulo externo**. Más información en [Implementacion - Planilla de relevamiento](https://github.com/TadeoRiganti/Alquilar-en-CABA/wiki/Planilla-de-relevamiento).


