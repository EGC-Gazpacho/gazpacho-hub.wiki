# Gazpacho-hub
Grupo 1  
Curso escolar: 2024/2025  
Asignatura: Evolución y gestión de la configuración  
## Miembros del grupo:
Abouri, Mohamed   
Cabello Ranea, Rafael  
Calderón Rodríguez, Francisco Javier   
González Lucena, Juan Antonio   
Ramírez Lara, Iván   
## Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues |     Work Item     |
|:------------------:|:-----:|:-------:|:---:|:----:|:------:|:-----------------:|
| Abouri, Mohamed  | 35    | 32      |  1235  |  44  |   6  | **11-Advanced Filtering:** Opciones avanzadas de búsqueda de Datasets|
| Cabello Ranea, Rafael  | 64    | 41     |  17218  |  35  |   18   | **9-Create Communities:** Crear, unirse y ver comunidades de usuarios |
| Calderón Rodríguez, Francisco Javier | 34    | 91    |   1803    | 17   |   2   | **31-Rate Datasets:** Puntuar Datasets y ver la puntuación |
| González Lucena, Juan Antonio  | 20    | 15      | 602  | 9   |   2   | **41-View User Profile:** Ver datasets subidos por los usuarios |
| Ramírez Lara, Iván  | 32,8    | 32      | 987  | 13   | 7     | **29-Download In different Formats:** Descargar cada Dataset en diferentes formatos  |
| TOTAL              | 185,8   |   211   | 21845 | 118  |  35   | N/A |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Horas: número de horas empleadas en el proyecto
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
El equipo gazpacho-hub-1 se ha integrado con el equipo gazpacho-hub-2 utilizando el mismo repositorio y compartiendo el acta fundacional para así realizar un proyecto más completo, aspirando a la máxima nota posible y aprendiendo los métodos de integración y despliegue continuo en un entorno más complejo.

# Resumen ejecutivo

El presente proyecto ha consistido en el desarrollo e implementación de mejoras funcionales, técnicas y organizativas en la plataforma UVLHub, con el objetivo de optimizar su operatividad y alinearla con estándares modernos de desarrollo de software. Este esfuerzo se ha enfocado en integrar nuevas capacidades funcionales, establecer un proceso eficiente de gestión del cambio y emplear prácticas avanzadas de despliegue continuo e integración continua para garantizar la calidad del producto.

### Objetivos del Proyecto

Los objetivos principales de este proyecto incluyeron:

Desarrollar funcionalidades clave que respondan a las necesidades de los usuarios de UVLHub, incluyendo la descarga masiva de datos, la gestión de bases de datos de respaldo, búsquedas avanzadas, un panel de control intuitivo y una experiencia de usuario mejorada en el restablecimiento de contraseñas.
Implementar un proceso estructurado de gestión del cambio, basado en la clasificación y priorización de issues, para asegurar una entrega eficiente y transparente.


Optimizar el flujo de trabajo del equipo mediante herramientas de integración continua, despliegue automatizado y pruebas exhaustivas, utilizando tecnologías como Docker, Vagrant y GitHub Actions.


### Implementación de Funcionalidades

Se desarrollaron cinco work items principales que fortalecen las capacidades de UVLHub: 
 
**Advanced Filtering:** Una funcionalidad que permite filtrar todos los conjuntos de datos disponibles a la hora de explorar los disponibles, optimizando la experiencia del usuario en la extracción de grandes volúmenes de datos.

**Create Communities:** Un módulo que permite la creación y gestión de comunidades, fomentando la participación e interacción de los usuarios tanto entre ellos como con los datasets o conjuntos de datos de la comunidad.

**Rate Datasets:** Un módulo que permite puntuar los conjuntos de datos y visualizar la media asignada a cada uno, permitiendo a los usuarios tomar mejores decisiones y compartir su opinión de forma numérica.

**View User Profile:** Un módulo que permite a los usuarios ver qué conjuntos de datos han subido.

**Download In Different Formats:** Una funcionalidad que permite descargar un conjunto de datos en el formato que considere más apropiado, optimizando la experiencia del usuario en la extracción de grandes volúmenes de datos.

### Gestión del Cambio y Estrategia de Trabajo

El éxito del proyecto fue posible gracias a un sólido enfoque en la gestión del cambio. Este enfoque se basó en:

**Taxonomía de issues:** Se estableció una clasificación de issues en Work Items (WI) e incidencias. Los WI representan mejoras planificadas, mientras que las incidencias corresponden a problemas imprevistos o defectos detectados.

**Prioridades claras:** Los WI e incidencias se priorizaron en niveles (High, Medium y Low) según su impacto y urgencia, garantizando que las tareas críticas recibieran atención inmediata.

**Flujo de trabajo definido:** Cada issue pasó por los estados de Todo, In Progress, In Review y Done, lo que permitió un seguimiento eficiente mediante herramientas como Jira o Trello.

Adicionalmente, se adoptó una estrategia de ramificación basada en una desviación de Gitflow para el desarrollo, utilizando ramas como main, develop, feature y actas. Esto garantizó una integración ordenada de nuevas características y un historial de cambios claro.

### Automatización y Calidad del Código

Para mantener altos estándares de calidad, se integraron pruebas automatizadas y workflows de integración continua:

#### Pruebas Automatizadas:

**Unitarias:** Validaron funciones y métodos individuales utilizando pytest.

**Integración:** Comprobaron la interacción entre diferentes módulos y servicios externos.

**Interfaz:** Simularon interacciones de usuarios con Selenium para verificar la funcionalidad visual.

**Rendimiento:** Usando Locust, se evaluó la capacidad de la plataforma para manejar múltiples usuarios simultáneos.

#### Workflows de GitHub Actions:

**Tests:** Automatizaron pruebas unitarias e integración, configurando el entorno y ejecutando verificaciones automáticamente.

**Lint:** Aseguraron la calidad del código Python mediante análisis con Flake8.

**Validación de commits:** Aplicaron políticas claras de mensajes de commit para mantener la coherencia en el historial de cambios.

**Aprobación de PRs:** Facilitaron la integración controlada de nuevas características a través de un sistema de revisiones automatizado y humano.

### Despliegue Continuo

El despliegue del proyecto se realizó empleando Docker y Vagrant, que permitieron automatizar y estandarizar el proceso:

#### Docker:

Se construyeron y publicaron imágenes en Docker Hub, etiquetadas con versiones específicas.
La imagen incluía configuraciones para dependencias, puertos expuestos y eliminación de cachés, garantizando un entorno limpio y optimizado para producción.

#### Vagrant:

Configuró máquinas virtuales para pruebas y despliegues, utilizando VirtualBox y Ansible para aprovisionar servicios esenciales.
Automatizó la creación de entornos consistentes, asegurando que las versiones de desarrollo y producción fueran equivalentes.

### Beneficios del Proyecto

Los resultados alcanzados ofrecen múltiples beneficios:

**Mejora en la experiencia del usuario:** Las funcionalidades implementadas optimizan procesos clave, como la gestión de datos y la autenticación.

**Aumento de la confiabilidad:** La integración de herramientas avanzadas y un flujo de trabajo estructurado garantizan un producto final estable y seguro.

**Escalabilidad y sostenibilidad:** El uso de Docker y Vagrant facilita la expansión del proyecto y reduce el tiempo de configuración para nuevos desarrolladores.


## Descripción del sistema

### Introducción
UVLHub es una aplicación web diseñada para facilitar la carga y gestión de archivos .uvl en repositorios personalizados, en este caso zenodo. El sistema actúa como una capa intermedia entre el usuario y los servicios de almacenamiento, asegurando una experiencia optimizada y simplificada para la gestión de datos.

### Funcionalidades principales

#### Carga de archivos UVL a repositorios personalizados
Una de las funcionalidades más destacadas de UVLHub es la capacidad de cargar archivos .uvl directamente a diferentes repositorios externos, en este caso a Zenodo, permitiendo una experiencia centralizada para la gestión de datos. Los usuarios pueden seleccionar el repositorio al que desean subir sus archivos, como Zenodo o GitHub, cada uno con su propia configuración específica.
Para facilitar el proceso, UVLHub proporciona una interfaz sencilla que guía al usuario en cada paso, desde la selección del archivo hasta la confirmación de la carga. 

#### Validación de los datos antes de la carga
La validación de datos es un aspecto crítico en UVLHub. Antes de subir cualquier archivo, el sistema realiza una serie de comprobaciones automáticas para garantizar que el archivo .uvl cumple con los requisitos establecidos. Estas validaciones incluyen la verificación de la estructura del archivo, el tamaño, y la integridad de los datos, asegurando que no se produzcan errores durante el proceso de carga.
Además, se valida la información proporcionada por el usuario, como el título, la descripción y los metadatos asociados al archivo. Esto no solo mejora la calidad de los datos subidos, sino que también garantiza la coherencia y el cumplimiento de los estándares de cada repositorio.

#### Notificaciones en tiempo real
UVLHub incorpora un sistema de notificaciones que informa al usuario sobre el progreso y el estado de las operaciones realizadas. Desde el inicio del proceso de carga hasta su finalización, el sistema genera mensajes claros que indican si la operación fue exitosa o si hubo errores.
Por ejemplo, si un archivo no cumple con los requisitos de validación, el sistema notifica inmediatamente al usuario, señalando el problema específico y ofreciendo soluciones. Este enfoque proactivo reduce la frustración y el tiempo dedicado a corregir errores, mejorando significativamente la experiencia del usuario.

#### Gestión de múltiples repositorios
Otra característica clave de UVLHub es su compatibilidad con múltiples plataformas de almacenamiento. Originalmente diseñado para trabajar con Zenodo, el sistema ha sido ampliado para incluir soporte para GitHub y Figshare(Como se verá en uno de los WIs). Esta expansión responde a la necesidad de los usuarios de diversificar sus opciones de almacenamiento, especialmente en entornos donde los requisitos de acceso y colaboración varían.
Cada repositorio tiene un módulo específico en UVLHub que gestiona la comunicación con su API respectiva. Por ejemplo, para GitHub, el sistema permite a los usuarios especificar detalles como el nombre del repositorio y el token de acceso, asegurando que la carga se realice de manera segura y eficiente.

### Arquitectura de UVLHUB

|        Componente       |                                                                                                Descripción                                                                                               |
|:-----------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Web Browser             | Interfaz con la que interactúa el usuario final. Permite acceder a la aplicación a través de un navegador web.                                                                                           |   |   |   |   |   |
| Web Application (Flask) | Aplicación principal desarrollada con Flask, un framework ligero de Python. Actúa como el núcleo del sistema, gestionando la lógica, las solicitudes del usuario y la interacción con otros componentes. |
| REST API                | Interfaz que permite la comunicación de la aplicación con sistemas externos y módulos específicos. Facilita el intercambio de datos entre componentes.                                                   |   
| Local Storage           | Sistema de almacenamiento local donde se guardan datos específicos, como configuraciones o archivos temporales.                                                                                          |
| APP DATA (MariaDB)      | Base de datos MariaDB donde se almacenan los datos principales de la aplicación, como información de usuarios, registros y otros datos críticos.                                                         |
| UVL Models              | Repositorio local de modelos UVL (archivos .uvl) que son gestionados por la aplicación. Permite el almacenamiento y recuperación de estos modelos.                                                       |
| Open Science (Zenodo)   | Plataforma de almacenamiento externo conectada a través de una API REST. Permite subir y recuperar datos científicos en el repositorio Zenodo.                                                           |
| AAFM (Flamapy)          | Integración con Flamapy, una herramienta externa utilizada para modelado de AAFM (Analytical Aspect Feature Models). Se accede a través de una API REST.                                                 |   |   |   |   |   |




### Cambios en el proyecto



#### 9-Create Communities (Dificultad:High)
Esta funcionalidad permite crear una comunidad a la que podrán unirse otros usuarios. El sistema proporciona una interfaz intuitiva para unirse y abandonar dicha comunidad, así como visualizar los datasets a los que están asociadas.

  
**Flujo del proceso (Creación/Unión):**

El usuario accede con su cuenta.   
En la opción "Explore Communities" se observa qué comunidades han sido creadas.   
El usuario pulsa el botón "Create New Community" para crear una nueva comunidad, o el nombre de una previamente creada.   
En caso de una ya creada, pulsa entonces el botón "Join Community" para unirse o "Leave Community" para abandonarla.   
En caso de una nueva, se habrá de introducir Nombre, Descripción y Tipo de Comunidad, y pulsar "Save Community".   


**Flujo del proceso (Gestión):**

El usuario accede con su cuenta.   
En la opción "My Communities" se observa de qué comunidades forma parte el usuario.   
Para gestionar la comunidad, el usuario dispone de tres botones: "Administrate Community", Administrar Comunidad; "Edit Community", Editar Comunidad; y "Delete Community", Eliminar Comunidad.   
Administar Comunidad nos permite eliminar miembros o hacerlos administradores.   
Editar Comunidad nos permite cambiar el nombre y la descripción de esta.   
Eliminar Comunidad nos permite eliminarla.   



#### 9-Advanced Filtering (Dificultad:High)
La funcionalidad de filtrado avanzado permite a los usuarios ser más concretos en la búsqueda de conjuntos de datos, especificando título, descripción, autores, etiquetas, archivos, tipo de publicación, número de características, número de productos, etc.


**Flujo del proceso:**

El usuario accede con su cuenta.   
El usuario accede al menú "Explore".   
En las barras de búsqueda de la derecha, indica las opciones pertinentes de filtrado.   
La página se actualiza, filtrando la selección elegida por el usuario.   



#### 31- Rate Datasets (Dificultad: Media)
Para la funcionalidad de puntuar conjuntos de datos se implementará una serie de estrellas que permitirá a los usuarios asignar puntuaciones a los Datasets, así como visualizar la media de las puntuaciones asignadas por todos los usuarios.


**Flujo del Proceso:**

El usuario accede con su cuenta.   
En "Home" y "Explore", se observa la puntuación en cada Dataset.   
El usuario accede a la visualización de un Dataset (botón "view dataset").   
El usuario pulsa, de la selección de la derecha, la estrella de 1 a 5.   
El usuario pulsa el botón "Rate".   
La página se actualiza para visualizar la nueva media.   



#### 29-Download In Different Formats (Dificultad: Media)
La funcionalidad de descarga en diferentes formatos permite a los usuarios descargar cada conjunto de datos en xml, json o yaml. El proceso se realiza mediante diferentes botones.

**Flujo del proceso:**

El usuario busca un conjunto de datos concreto.   
El usuario accede a la visualización de un Dataset (botón "view dataset").   
El usuario pulsa el botón "Download in .xml", "Download in .yaml", ó "Download in .json".   
Se descarga un archivo comprimido que contiene el conjunto de datos en el formato indicado.   



#### 41-View User Profile (Dificultad: Baja)
La funcionalidad de ver perfil de usuario permite al usuario observar qué conjuntos de datos ha subido cada usuario.


**Flujo del Proceso:** 

El usuario accede con su cuenta.   
El usuario accede a la opción "List of users".   
En pantalla podrá visualizar todos los usuarios del sistema y qué datasets o conjuntos de datos han subido a la plataforma.   


## Visión Global del Proceso de Desarrollo

El proceso de desarrollo seguido en este proyecto combina estrategias modernas de gestión del ciclo de vida del software con herramientas que promueven la colaboración. Este enfoque asegura un desarrollo ágil, organizado y escalable, desde la planificación inicial hasta la implementación de cambios en producción. A continuación, se describen los aspectos clave del proceso y su integración con las herramientas utilizadas.

### Estrategia de Ramificación

Para gestionar de manera efectiva los cambios y colaboraciones, se ha adoptado una estrategia de ramificación basada en una desviación de Gitflow. Este enfoque utiliza un conjunto fijo de ramas que cumplen roles específicos:

**Rama main:** Actúa como el tronco principal del proyecto. Esta rama siempre contiene una versión estable y lista para ser desplegada en producción. Su mantenimiento implica fusionar únicamente cambios que han sido completamente probados e integrados.

**Rama develop:** Es el centro de integración del trabajo en progreso. Todas las nuevas características o correcciones pasan por esta rama antes de ser fusionadas en main. Esto asegura que el equipo siempre tenga un entorno actualizado para pruebas y desarrollo colaborativo.

**Ramas feature:** Se crean a partir de develop y representan unidades de trabajo específicas, como nuevas funcionalidades o mejoras. Una vez completado el desarrollo y las pruebas, estas ramas se fusionan nuevamente en develop, permitiendo que la rama principal del desarrollo evolucione de forma incremental.

**Ramas fix:** Se crean para solucionar errores de alto impacto en el proyecto. La creación de estas ramas se valorará según su necesidad.

**Rama actas:** Exclusiva para la gestión de documentación relacionada con las reuniones del proyecto. Su propósito es mantener un registro organizado de las decisiones y discusiones clave.

### Herramientas Utilizadas

El proceso de desarrollo se apoya en GitHub como plataforma central para la colaboración, el control de versiones y la automatización de tareas. Las principales herramientas y prácticas implementadas incluyen:   

**GitHub Issues:** Sirven para planificar, priorizar y documentar las tareas del proyecto. Cada issue representa un elemento de trabajo, como una nueva funcionalidad, realización de tests, corrección de errores o tarea de documentación.   

**Proyectos de GitHub:** Se han utilizado tableros de proyectos para organizar y visualizar el flujo de trabajo. Estos tableros permiten clasificar las tareas en columnas como "Pendiente", "En Progreso" y "Terminado", facilitando la gestión de prioridades y el seguimiento del progreso.   

**GitHub Workflows:** Automatizan procesos clave, como la integración continua (CI), la entrega continua (CD) y la ejecución de pruebas. Los workflows también verifican la calidad del código y aseguran que se cumplan los estándares del proyecto.   

Ciclo de Vida de un Cambio: De la Propuesta a la Producción.   
Para ilustrar el ciclo de vida del desarrollo, se presenta el siguiente ejemplo de un cambio propuesto al sistema:   
Cambio Propuesto: Borrar un workflow sin utilizar de DockerHub, ya que había dos y uno era redundante.   


Planificación y Creación del Issue:

Se crea un issue en GitHub titulado "Eliminar workflow redundante de DockerHub". La descripción incluye el motivo del cambio y los pasos previstos para ejecutarlo.   
El issue se prioriza y se asigna al desarrollador encargado.   


Creación de la Rama Feature:

A partir de la rama develop, se crea una nueva rama feature llamada feature/remove-dockerhub-workflow.   
La rama está vinculada al issue correspondiente, asegurando trazabilidad.   


Desarrollo:

En la rama feature, se elimina el archivo de configuración del workflow redundante.   

Se realiza un commit descriptivo, como:
"chore: eliminar workflow redundante de DockerHub."


Pruebas:

Se ejecutan pruebas para garantizar que el sistema sigue funcionando correctamente sin el workflow eliminado.   
Los workflows restantes son validados para confirmar que continúan operativos.   


Revisión de Código:

Se crea un pull request (PR) para fusionar la rama feature en develop.   
El equipo revisa el PR, asegurándose de que el archivo correcto haya sido eliminado y que no existan impactos negativos.   


Integración en Develop:

Después de aprobar el PR, los cambios se fusionan en develop. Esto dispara un workflow que valida el estado del repositorio tras el cambio.   
Preparación para Producción:
Cuando develop está listo para un lanzamiento, se crea un PR para fusionar los cambios en main.   
Se etiquetan los cambios con un número de versión, como v1.2.1.   


Despliegue en Producción:

Los cambios en main activan un workflow de entrega continua, implementando el repositorio actualizado en producción.   
Se verifica en el entorno de producción que el workflow redundante ya no esté presente y que el sistema funcione correctamente.   



## Entorno de desarrollo 

En el desarrollo de proyectos de software modernos, es crucial adoptar un enfoque estructurado y ágil que garantice no solo la calidad del producto final, sino también la eficiencia en el proceso de desarrollo y la facilidad para mantener y escalar el sistema. Este enfoque debe incluir una correcta configuración de entornos de desarrollo, una gestión adecuada de versiones y una integración y despliegue continuo (CI/CD) bien definida. En nuestro proyecto de gestión de alquileres de pisos, hemos implementado estas prácticas y herramientas para asegurar una alta disponibilidad, rendimiento y consistencia en todas las fases del ciclo de vida del desarrollo, desde el código inicial hasta el despliegue final en producción.   

Para alcanzar estos objetivos, hemos utilizado tecnologías modernas que permiten una integración fluida entre los diferentes módulos y una colaboración eficiente entre los miembros del equipo de desarrollo. Entre las herramientas clave que hemos integrado en el proceso de desarrollo, destacan Docker, Git y un sistema de CI/CD automatizado. Estas herramientas, junto con las mejores prácticas de desarrollo ágil, nos permiten entregar características de alta calidad en plazos reducidos y mantener un código limpio y modular.   

Además, en este proyecto hemos adoptado un enfoque basado en contenedores y entornos virtuales para gestionar de manera eficiente las dependencias, bases de datos y otros componentes del sistema. Esto garantiza que el entorno de desarrollo y producción sea consistente y escalable. La integración continua se ha establecido para automatizar las pruebas y el despliegue de nuevas funcionalidades, lo que facilita un ciclo de desarrollo rápido y con menos riesgos. A continuación, se detallan las herramientas utilizadas.   

### Entorno de Desarrollo Utilizado

El sistema se ha desarrollado tomando como base un fork del proyecto UVLHub alojado en un repositorio independiente. Este repositorio ha permitido la gestión de las Work Items (WIs) y el desarrollo controlado de nuevas funcionalidades.   
Herramientas Principales y Versiones Usadas:

|   Herramienta  |                       Descripción                       |
|:--------------:|:-------------------------------------------------------:|
| Python         | Lenguaje principal para el backend y scripts.           |
| Flask          | Framework de desarrollo web para manejar la API.        |
| Docker         | Contenerización del sistema y despliegue.               |
| Vagrant        | Herramienta para configurar entornos virtualizados.     |
| GitHub Actions | Herramienta CI/CD para automatizar el flujo de trabajo. |
| Codacy         | Análisis automático del código para asegurar calidad.   |
| Docker Hub     | Almacenamiento de imágenes Docker.                      |
| Render         | Plataforma de despliegue en la nube.                    |
| Vagrant        | Despliegue y configuración local de entornos.           |

### Instalación del Sistema

A continuación, se detallan los pasos a seguir para configurar y ejecutar el sistema tanto en un entorno local como en los subsistemas relacionado.
En este proyecto, hemos utilizado Visual Studio Code (como el entorno de desarrollo principal. Visual Studio Code es un editor de código fuente ligero y potente que ofrece soporte para una gran variedad de lenguajes y herramientas, lo que facilita la integración con otras tecnologías y flujos de trabajo, como Git, Docker y herramientas de CI/CD.   

VSCode se ha configurado con varias extensiones y características clave que han optimizado el flujo de trabajo del equipo de desarrollo, tales como:
Extensiones de Python: Para facilitar la escritura, depuración y ejecución de scripts Python( como Docker, Flake8…).   
Git y GitHub: Facilita el uso de servicios como Git y GitHub para gestionar el control de versiones de manera eficiente, realizar commits, pull requests y gestionar ramas.   



#### Requisitos Previos

Asegúrate de contar con las siguientes herramientas instaladas en tu sistema:   
Git: Para clonar y gestionar el repositorio.   
Docker: Para ejecutar el sistema en contenedores.   
Python : Necesario para ejecutar el entorno Flask.   
Vagrant: Para configurar el entorno virtualizado.   
Render: Plataforma configurada previamente para despliegue en la nube.   

### Integración Continua y Despliegue Continuo (CI/CD)

Se ha implementado un pipeline automatizado que asegura la calidad del código, el testeo y el despliegue eficiente del sistema. El flujo de trabajo incluye los siguientes pasos:   
Commit Validator:
Verificación automática de los commits para asegurar el cumplimiento de las convenciones de mensajes y calidad.   
Lint:
Uso de herramientas como flake8 y black para análisis estático y formateo automático del código.   
Codacy:
Análisis automático del código fuente para identificar errores, problemas de seguridad y estándares de calidad.   
Run Tests:
Ejecución de pruebas unitarias y de integración con herramientas como pytest. Los tests se ejecutan automáticamente en cada push o pull request.   
PR Agent Approval:
Revisión automatizada de pull requests mediante agentes que verifican las pruebas y el análisis de calidad.   
Publicar Imágenes Docker:
Se generan imágenes Docker a partir del código validado y se publican automáticamente en Docker Hub.   
Despliegue en Render:
Automatización del despliegue en la plataforma Render, asegurando alta disponibilidad y accesibilidad.   
Despliegue con Vagrant:
Para entornos locales o de pruebas, se automatiza el despliegue usando Vagrant.   

### Subsystems Relacionados

El sistema interactúa con los siguientes subsistemas:   
Base de datos: MariaDB configurada para almacenar la información necesaria.   
Docker Hub: Almacenamiento de imágenes del sistema para facilitar el despliegue.   
Render: Plataforma para despliegue continuo en producción.   
Codacy: Servicio externo para análisis y reporte de la calidad del código.   
La configuración del entorno, la automatización con CI/CD y el uso de herramientas modernas como Docker y Vagrant aseguran que el sistema sea escalable, fácil de instalar y mantener. La documentación clara y los procesos definidos facilitan la incorporación de nuevos desarrolladores y la expansión del proyecto.   


