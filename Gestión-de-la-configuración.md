## 📋 Introducción

En **Line Counters**, la **gestión de la configuración** es crucial para asegurar que nuestros documentos, plantillas y código evolucionen de manera controlada y eficiente. Implementamos procedimientos claros para el **control de versiones** y el almacenamiento de documentos y plantillas, siguiendo un enfoque estandarizado que facilita la **trazabilidad** y el acceso a las versiones históricas.

## 🗂️ Control de versiones

El control de versiones se lleva a cabo de manera organizada para garantizar la correcta gestión de cada modificación en los documentos y plantillas. Cada vez que se crea una nueva versión de un documento, se debe seguir el siguiente proceso:

### 📄 Creación de la versión

Al generar una nueva versión de un documento o plantilla, se debe crear una **copia** del documento actual, la cual se etiquetará como la nueva versión. Esta copia será nombrada siguiendo la nomenclatura de versiones establecida, y la versión anterior será trasladada a la carpeta correspondiente según el procedimiento descrito en "Almacenamiento de la versión anterior".

### 🔢 Nombrado de la versión

La nomenclatura para el versionado de los documentos debe seguir el formato:  
**"Nombre del documento + _Ver_ + _el número de la versión_"**, separados por un guion bajo.  
**Ejemplo**: `LC-ManualDeUsuario_Ver02_`.  
En el caso de las carpetas raíces, se deberá nombrar como: **_Ver_ + el número de la versión**, ejemplo: _Ver_01.  
Para las versiones de carpetas para almacenamiento se deberá seguir el formato: **"Nombre de la carpeta + _Ver_ + _el número de la versión_"**, ejemplo: `Recursos_Ver01_`.

### 🗃️ Almacenamiento de la versión anterior

Todas las versiones anteriores de los documentos se archivarán en una carpeta denominada [**Versiones Anteriores**](https://drive.google.com/drive/u/0/folders/1l1Us3E0RMB0kNyOoUh_9x-GAxMPBg39e).  
En esta carpeta se almacenará cada versión correspondiente dentro de una carpeta general, denominada conforme a los lineamientos de nombrado. Esta carpeta sirve como **repositorio seguro** para las versiones previas, organizadas en sus respectivas carpetas y archivos con sus versiones y nombres correspondientes, permitiendo su recuperación si es necesario.

## 📝 Nomenclatura y almacenamiento de versiones de plantillas

Al **llenar una plantilla**, se debe agregar una identificación adicional a la nomenclatura, que refleje la **fecha** en que se completó la plantilla. Esta fecha debe seguir el formato **_AAAA_MM_DD_**, separada por un guion bajo.  
**Ejemplo**: `LC-ReporteRevision2025_02_24`.

## 💻 Versionado del código

La gestión del versionado del código se realiza utilizando la plataforma **GitHub** en el repositorio de la organización [LineCounters](https://github.com/LineCounters), donde se almacenarán las versiones del código fuente.  
El proceso de versionado de código sigue el flujo de trabajo establecido en el sistema de control de versiones y está alineado con las prácticas de desarrollo, como el uso de **ramas**, **etiquetas** y **Pull Requests**.
