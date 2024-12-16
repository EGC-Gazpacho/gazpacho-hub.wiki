# Gazpacho-hub
Grupo 2  
Curso escolar: 2024/2025  
Asignatura: Evolución y gestión de la configuración  
## Miembros del grupo:
Borrego Angulo, Hugo  
Duque Colete, Rafael  
Martínez Reviriego, Andrés  
Rodríguez Reina, Javier  
Romero Sánchez, Rubén
## Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues |     Work Item     |
|:------------------:|:-----:|:-------:|:---:|:----:|:------:|:-----------------:|
| Borrego Angulo, Hugo  | HH    | 13      | 352  | 8   | 3    | **24-Download all datasets:** crear botón para descargar todos los datasets del respositorio|
| Duque Colete, Rafael  | HH    | 120     | 6376  | 43   | 9     | **5-Select backup database:** realizar backup del dataset a github |
| Martínez Reviriego, Andrés | HH    | 43      | 3,150  | 8   | 5     | **14-Search queries:** explorar modelos y poder descargarlos |
| Rodríguez Reina, Javier  | HH    | 51      | 3041  | 24  | 7     | **34-Dashboard:** mostrar estadísticas de datasets y usuarios |
| Romero Sánchez, Rubén  | HH    | 12      | 667  | 9   | 4     | **38-Remember my password:** restablecer la contraseña del usuario  |
| TOTAL              | tHH   | 239     | 13586 | 92  | 28    | N/A |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Horas:** número de horas empleadas en el proyecto (en nuestro proyecto el trabajo en horas ha sido equilibrado entre los miembros del equipo)
* **Commits:** solo contar los commits hechos por miembros del equipo, no lo commits previos
* **LoC (líneas de código):** solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test:** solo contar los test realizados por el equipo nuevos
* **Issues:** solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* **Work Item:** principal WI del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
El equipo gazpacho-hub-2 se ha integrado con el equipo gazpacho-hub-1 utilizando el mismo repositorio y compartiendo el acta fundacional para así realizar un proyecto más completo, aspirando a la máxima nota posible y aprendiendo los métodos de integración y despliegue continuo en un entorno más complejo.

# Resumen ejecutivo

El presente proyecto ha consistido en el desarrollo e implementación de mejoras funcionales, técnicas y organizativas en la plataforma UVLHub, con el objetivo de optimizar su operatividad y alinearla con estándares modernos de desarrollo de software. Este esfuerzo se ha enfocado en integrar nuevas capacidades funcionales, establecer un proceso eficiente de gestión del cambio y emplear prácticas avanzadas de despliegue continuo e integración continua para garantizar la calidad del producto.

### Objetivos del Proyecto

Los objetivos principales de este proyecto incluyeron:

Desarrollar funcionalidades clave que respondan a las necesidades de los usuarios de UVLHub, incluyendo la descarga masiva de datos, la gestión de bases de datos de respaldo, búsquedas avanzadas, un panel de control intuitivo y una experiencia de usuario mejorada en el restablecimiento de contraseñas.
Implementar un proceso estructurado de gestión del cambio, basado en la clasificación y priorización de issues, para asegurar una entrega eficiente y transparente.


Optimizar el flujo de trabajo del equipo mediante herramientas de integración continua, despliegue automatizado y pruebas exhaustivas, utilizando tecnologías como Docker, Vagrant y GitHub Actions.


### Implementación de Funcionalidades

Se desarrollaron cinco work items principales que fortalecen las capacidades de UVLHub: 
 
* **Download All Datasets:** Una funcionalidad que permite descargar todos los conjuntos de datos disponibles con un solo clic, optimizando la experiencia del usuario en la extracción de grandes volúmenes de datos.

* **Select Backup Database:** Un módulo que facilita la selección y gestión de bases de datos de respaldo, aumentando la seguridad y confiabilidad de la información almacenada.

* **Search Queries:** Un motor de búsqueda avanzada que permite realizar consultas de modelos de forma eficiente, mejorando el acceso a información específica.

* **Dashboard:** Un panel de control interactivo que proporciona métricas clave y datos relevantes a los usuarios, diseñado con un enfoque en claridad visual y usabilidad.

* **Remember My Password:** Una funcionalidad que permite restablecer la contraseña de un usuario en el caso de haberla olvidado, a través de un mensaje de correo electrónico.

### Gestión del Cambio y Estrategia de Trabajo

El éxito del proyecto fue posible gracias a un sólido enfoque en la gestión del cambio. Este enfoque se basó en:

* **Taxonomía de issues:** Se estableció una clasificación de issues en Work Items (WI) e incidencias. Los WI representan mejoras planificadas, mientras que las incidencias corresponden a problemas imprevistos o defectos detectados.

* **Prioridades claras:** Los WI e incidencias se priorizaron en niveles (High, Medium y Low) según su impacto y urgencia, garantizando que las tareas críticas recibieran atención inmediata.

* **Flujo de trabajo definido:** Cada issue pasó por los estados de Todo, In Progress, In Review y Done, lo que permitió un seguimiento eficiente mediante herramientas como Jira o Trello.

Adicionalmente, se adoptó una estrategia de ramificación basada en una desviación de Gitflow para el desarrollo, utilizando ramas como main, develop, feature y actas. Esto garantizó una integración ordenada de nuevas características y un historial de cambios claro.

### Automatización y Calidad del Código

Para mantener altos estándares de calidad, se integraron pruebas automatizadas y workflows de integración continua:

#### Pruebas Automatizadas:

* **Unitarias:** Validaron funciones y métodos individuales utilizando pytest.

* **Integración:** Comprobaron la interacción entre diferentes módulos y servicios externos.

* **Interfaz:** Simularon interacciones de usuarios con Selenium para verificar la funcionalidad visual.

* **Rendimiento:** Usando Locust, se evaluó la capacidad de la plataforma para manejar múltiples usuarios simultáneos.

#### Workflows de GitHub Actions:

* **Tests:** Automatizaron pruebas unitarias e integración, configurando el entorno y ejecutando verificaciones automáticamente.

* **Lint:** Aseguraron la calidad del código Python mediante análisis con Flake8.

* **Validación de commits:** Aplicaron políticas claras de mensajes de commit para mantener la coherencia en el historial de cambios.

* **Aprobación de PRs:** Facilitaron la integración controlada de nuevas características a través de un sistema de revisiones automatizado y humano.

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

* **Mejora en la experiencia del usuario:** Las funcionalidades implementadas optimizan procesos clave, como la gestión de datos y la autenticación.

* **Aumento de la confiabilidad:** La integración de herramientas avanzadas y un flujo de trabajo estructurado garantizan un producto final estable y seguro.

* **Escalabilidad y sostenibilidad:** El uso de Docker y Vagrant facilita la expansión del proyecto y reduce el tiempo de configuración para nuevos desarrolladores.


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

#### 5-Select Backup Dataset (Dificultad:High)
Esta funcionalidad permite realizar una copia de seguridad del dataset en un repositorio de GitHub. El sistema proporciona una interfaz intuitiva para seleccionar el conjunto de datos que se desea respaldar y, posteriormente, se realiza la subida automática al repositorio configurado. La integración con la API de GitHub asegura que el proceso sea seguro, eficiente y que los datos se almacenen correctamente.

Los usuarios podrán definir el mensaje de commit, el nombre de la organización/dueño, repositorio y si es nuevo o existente, rama a la que se quiere subir, tipo de licencia, además  proporcionar un token de acceso y verificar que los archivos se han transferido con éxito. Esta funcionalidad es fundamental para garantizar la preservación y disponibilidad de los datos en caso de pérdida o fallos locales.
  
**Pasos principales del proceso:**
Seleccionar el dataset que se desea respaldar.
Proporcionar credenciales y configuración del repositorio en GitHub.
Subir automáticamente el dataset al repositorio utilizando la API de GitHub.
Notificar al usuario sobre el éxito o fallo del proceso.

![image](https://github.com/user-attachments/assets/adb39337-1ba0-435c-92ec-3e35fbfe074a)


#### 14- Search Queries (Dificultad:High)
La funcionalidad de búsqueda de modelos proporciona a los usuarios una herramienta para explorar y localizar modelos UVL dentro del sistema. La interfaz permite realizar consultas avanzadas mediante palabras claves, facilitando la búsqueda de modelos relevantes. Una vez encontrados, los usuarios podrán descargarlos directamente desde la plataforma.

**Características clave:**
Filtros avanzados: búsqueda por nombre
Opción de descargar modelos específicos seleccionados por el usuario.
Esto resulta útil para usuarios que trabajan en proyectos colaborativos o que necesitan acceder rápidamente a modelos específicos para reutilizarlos o analizarlos.

![image](https://github.com/user-attachments/assets/48f16e02-ee0f-4f2c-96a2-cebfe130bbcf)


#### 24- Download All Dataset (Dificultad: Media)
Se implementará un botón específico que permite descargar todos los datasets del repositorio en todos los formato. Esta funcionalidad está orientada a usuarios que necesitan una copia completa de todos los modelos UVL o datos almacenados. El sistema comprimirá los archivos en un formato  para facilitar su transferencia y posterior acceso.


**Funcionamiento:**
El usuario hace clic en el botón “Download all Datasets!”.
El sistema recopila todos los datasets del repositorio.
Se genera automáticamente un archivo comprimido que incluye todos los dataset y los archivos en todos los formatos.
El archivo se descarga en el dispositivo del usuario.
Esta opción simplifica el acceso a grandes volúmenes de información y ahorra tiempo a los usuarios al evitar descargas individuales.

![image](https://github.com/user-attachments/assets/48dfa592-55e1-4274-a2d8-6ba472e44468)
![image](https://github.com/user-attachments/assets/2e4fd17f-6e3f-4d99-a3f8-9794d19ee792)



#### 34- Dashboard (Dificultad: Media)
La funcionalidad de Dashboard permite visualizar de manera gráfica distintas estadísticas relacionadas con los datasets de todo uvlhub y los datasets de el usuario logueado.
Los dashboards están divididos en generales y de usuarios:

**Generales:**
Estadísticas generales.
Número de datasets por autor.
Número de descargas/visualicaciones por dataset .
Número de descargas/visualiaciones en los últimos meses.

**De usuario:** 
Gráfico de tartas con las descargas/visualizaciones por cada dataset del usuario logueado. 
Número de descargas/visualizaciones de datasets del usuario logueado en los últimos meses.

**Caracterísiticas destacadas:** 
Visualización mediante gráficos interactivos (tabla, barras, líneas y diagrama de tarta).
Actualización en tiempo real de las métricas.

**Nota importante:** Los seeder iniciales no tienen ni descargas ni visualizaciones asociadas a los datasets por lo que no muestran datos en las gráficas. Para que aparezcan deben descargarse o visualizarse algunos datasests. 

![image](https://github.com/user-attachments/assets/1f78bb1b-6789-4b14-a11c-078a056d4123)


#### 38- Remember My Password (Dificultad: Baja)
La funcionalidad de restablecimiento de contraseña permite a los usuarios recuperar el acceso a su cuenta en caso de olvidar su contraseña. El proceso incluye un sistema seguro y automatizado que valida la identidad del usuario y genera una nueva contraseña.

**Flujo del proceso:**
El usuario hace clic en la opción “ Forgot your password?” en la interfaz de inicio de sesión.
Se solicita el correo electrónico asociado a la cuenta del usuario.
El sistema envía un correo electrónico con un enlace seguro para restablecer la contraseña.
El usuario accede al enlace, establece una nueva contraseña y confirma el cambio.
Se notifica al usuario que la contraseña ha sido restablecida con éxito.
Esta funcionalidad mejora la experiencia del usuario y garantiza un proceso sencillo y seguro para recuperar el acceso a la plataforma.

![image](https://github.com/user-attachments/assets/c90ddb2a-23d5-45fb-af85-66ad25aed2e7)
![image](https://github.com/user-attachments/assets/4b79414c-8860-4b68-a4ef-51d786d6aa7e)



## Visión Global del Proceso de Desarrollo

El proceso de desarrollo seguido en este proyecto combina estrategias modernas de gestión del ciclo de vida del software con herramientas que promueven la colaboración. Este enfoque asegura un desarrollo ágil, organizado y escalable, desde la planificación inicial hasta la implementación de cambios en producción. A continuación, se describen los aspectos clave del proceso y su integración con las herramientas utilizadas.

### Estrategia de Ramificación

Para gestionar de manera efectiva los cambios y colaboraciones, se ha adoptado una estrategia de ramificación basada en una desviación de Gitflow. Este enfoque utiliza un conjunto fijo de ramas que cumplen roles específicos:

* **Rama main:** Actúa como el tronco principal del proyecto. Esta rama siempre contiene una versión estable y lista para ser desplegada en producción. Su mantenimiento implica fusionar únicamente cambios que han sido completamente probados e integrados.

* **Rama develop:** Es el centro de integración del trabajo en progreso. Todas las nuevas características o correcciones pasan por esta rama antes de ser fusionadas en main. Esto asegura que el equipo siempre tenga un entorno actualizado para pruebas y desarrollo colaborativo.

* **Ramas feature:** Se crean a partir de develop y representan unidades de trabajo específicas, como nuevas funcionalidades o mejoras. Una vez completado el desarrollo y las pruebas, estas ramas se fusionan nuevamente en develop, permitiendo que la rama principal del desarrollo evolucione de forma incremental.

* **Ramas fix:** Se crean para solucionar errores de alto impacto en el proyecto. La creación de estas ramas se valorará según su necesidad.

* **Rama actas:** Exclusiva para la gestión de documentación relacionada con las reuniones del proyecto. Su propósito es mantener un registro organizado de las decisiones y discusiones clave.

### Herramientas Utilizadas

El proceso de desarrollo se apoya en GitHub como plataforma central para la colaboración, el control de versiones y la automatización de tareas. Las principales herramientas y prácticas implementadas incluyen:

* **GitHub Issues:** Sirven para planificar, priorizar y documentar las tareas del proyecto. Cada issue representa un elemento de trabajo, como una nueva funcionalidad, realización de tests, corrección de errores o tarea de documentación.

* **Proyectos de GitHub:** Se han utilizado tableros de proyectos para organizar y visualizar el flujo de trabajo. Estos tableros permiten clasificar las tareas en columnas como "Pendiente", "En Progreso" y "Terminado", facilitando la gestión de prioridades y el seguimiento del progreso.

* **GitHub Workflows:** Automatizan procesos clave, como la integración continua (CI), la entrega continua (CD) y la ejecución de pruebas. Los workflows también verifican la calidad del código y aseguran que se cumplan los estándares del proyecto.

### Ciclo de Vida de un Cambio: De la Propuesta a la Producción

#### Introducción
El ciclo comienza con la valoración del impacto del cambio. En esta etapa, se analiza si la modificación solicitada tendrá un impacto significativo en el sistema. A partir de esta evaluación, se determina el flujo de trabajo a seguir:

##### Cambios con impacto significativo:

Si el cambio se valora como alto impacto , se crea una nueva rama para gestionar su desarrollo de manera aislada.
Paralelamente, se crea una issue en el sistema de gestión de incidencias para documentar el cambio, definir su alcance y dar seguimiento al progreso.
Esto permite realizar pruebas exhaustivas y minimizar los riesgos de afectar otras funcionalidades del sistema.

##### Cambios con bajo impacto:

Si el cambio se considera de bajo impacto, este se corrige directamente en la rama principal de trabajo que afecte al cambio
Aun cuando el cambio sea sencillo, se crea una issue para documentarlo formalmente y mantener un historial de modificaciones. Esto garantiza la trazabilidad y facilita el seguimiento de todas las acciones realizadas en el proyecto.

#### Cambio Propuesto

Para ilustrar el ciclo de vida del desarrollo, se presenta el siguiente ejemplo de un cambio propuesto al sistema:

**Cambio propuesto:** Borrar un workflow sin utilizar: deployment_on_dockerhub, ya que había dos y uno era redundante y no se usaba.
Se valora el impacto del cambio: En este caso como se trataba de eliminar un workflow entero y afecta al despliegue continuo, es un cambio con un impacto alto, por lo cúal habrá que crear la rama correspondiente y su issue.

* #### Planificación y Creación del Issue:

   Se crea un issue en GitHub titulado "Eliminar workflow redundante de DockerHub". La descripción incluye el motivo del cambio y los pasos previstos       para ejecutarlo.El issue se prioriza y se asigna al desarrollador encargado.

* #### Creación de la Rama Feature:

   A partir de la rama develop, se crea una nueva rama feature llamada
   fix/remove-dockerhub-workflow.
   La rama está vinculada al issue correspondiente, asegurando trazabilidad.

* #### Desarrollo:

   En la rama feature, se elimina el archivo de configuración del workflow redundante.
   Se realiza un commit descriptivo, como:
   fix: Delete dockerhub workflow unused

* #### Pruebas:

   Se ejecutan las pruebas automatizadas para garantizar que el sistema sigue funcionando correctamente sin el workflow eliminado.
   Los workflows restantes son validados para confirmar que continúan operativos.

* #### Revisión de Código:

   Se crea un pull request (PR) para fusionar la rama feature en develop.
   El equipo revisa el PR, asegurándose de que el archivo correcto haya sido eliminado y que no existan impactos negativos.

* #### Integración en Develop:

   Después de aprobar el PR, los cambios se fusionan en develop. Esto dispara un workflow que valida el estado del repositorio tras el cambio.

* #### Preparación para Producción:

   Cuando develop está listo para un lanzamiento, se crea un PR para fusionar los cambios en main.

* #### Despliegue en Producción:

   Los cambios en main activan un workflow de despliegue continuo e integración continua , implementando el repositorio actualizado en producción.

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
* Git: Para clonar y gestionar el repositorio.
* Docker: Para ejecutar el sistema en contenedores.
* Python : Necesario para ejecutar el entorno Flask.
* Vagrant: Para configurar el entorno virtualizado.
* Render: Plataforma configurada previamente para despliegue en la nube.

### Integración Continua y Despliegue Continuo (CI/CD)

Se ha implementado un pipeline automatizado que asegura la calidad del código, el testeo y el despliegue eficiente del sistema. El flujo de trabajo incluye los siguientes pasos:
* Commit Validator:
Verificación automática de los commits para asegurar el cumplimiento de las convenciones de mensajes y calidad.
* Lint:
Uso de herramientas como flake8 y black para análisis estático y formateo automático del código.
* Codacy:
Análisis automático del código fuente para identificar errores, problemas de seguridad y estándares de calidad.
* Run Tests:
Ejecución de pruebas unitarias y de integración con herramientas como pytest. Los tests se ejecutan automáticamente en cada push o pull request.
* PR Agent Approval:
Revisión automatizada de pull requests mediante agentes que verifican las pruebas y el análisis de calidad.
* Publicar Imágenes Docker:
Se generan imágenes Docker a partir del código validado y se publican automáticamente en Docker Hub.
* Despliegue en Render:
Automatización del despliegue en la plataforma Render, asegurando alta disponibilidad y accesibilidad.
* Despliegue con Vagrant:
Para entornos locales o de pruebas, se automatiza el despliegue usando Vagrant.

### Subsystems Relacionados

El sistema interactúa con los siguientes subsistemas:
* Base de datos: MariaDB configurada para almacenar la información necesaria.
* Docker Hub: Almacenamiento de imágenes del sistema para facilitar el despliegue.
* Render: Plataforma para despliegue continuo en producción.
* Codacy: Servicio externo para análisis y reporte de la calidad del código.
La configuración del entorno, la automatización con CI/CD y el uso de herramientas modernas como Docker y Vagrant aseguran que el sistema sea escalable, fácil de instalar y mantener. La documentación clara y los procesos definidos facilitan la incorporación de nuevos desarrolladores y la expansión del proyecto.

## Ejercicio de propuesta de cambio

A continuación, se presenta un ejercicio práctico que ilustra el proceso completo para implementar un cambio en un proyecto. Este ejercicio está orientado a mostrar cómo gestionar la evolución del proyecto y la configuración del código utilizando herramientas y comandos específicos.

### Cambio propuesto

Modificar una gráfica de tipo donut en el dashboard del proyecto por una gráfica de tipo tarta.

### Proceso detallado

1.  **Evaluación del impacto del cambio**

    Se analiza si el cambio tiene un impacto alto o bajo en el sistema. Esto incluye determinar si afecta a otras funcionalidades, si hay dependencias en el código o si requiere modificaciones adicionales.

2.  **Creación de un issue**

    Crear un issue en el tablero del proyecto para registrar el cambio propuesto.
    Asignar una prioridad, describir claramente los pasos necesarios y asignar responsables para la tarea.

3.  **Sincronización del repositorio**

    Actualizar la copia local del repositorio con la última versión del código.
    Accedemos a la rama para trabajar en el cambio.

4.  **Modificación del código**

    Realizar el cambio necesario en el código para sustituir la gráfica de tipo donut por una gráfica de tipo tarta.
    Actualizar cualquier configuración, plantilla o script necesario para reflejar el cambio.

5.  **Preparar los cambios para ser enviados al repositorio remoto**

    Agregar los archivos modificados al staging area.
    Hacer un commit describiendo brevemente el cambio:

6. **Enviar los cambios al repositorio remoto**

    Subir los cambios a la rama remota correspondiente:

7. **Creación de Pull Request (PR)**

    Crear una Pull Request desde feature/49-dashboard hacia develop en el repositorio remoto.

8.  **Verificación en CI/CD**

    Validar que los pipelines de CI/CD pasan correctamente. Este paso garantiza que el cambio no rompe ninguna funcionalidad existente.

9.  **Revisión del código**

    Revisar la Pull Request, comentar y aprobar si es necesario.

10. **Integración en la rama principal de desarrollo**

    Una vez aprobada la Pull Request, se realiza el merge hacia la rama develop.

11. **Preparación para producción**

    Crear una nueva Pull Request desde develop hacia main.
    Verificar que los pipelines de CI/CD siguen pasando correctamente.

12. **Despliegue**
     
    Una vez aprobada la Pull Request hacia main, se despliega el cambio en el entorno de producción, verificando que el dashboard muestra correctamente la gráfica de tipo tarta.

13. **Cerrar el issue**

    Una vez confirmado el despliegue exitoso, mover la tarea a la columna Done en el tablero del proyecto.

## Conclusiones y Trabajo Futuro  

### Conclusiones  
El desarrollo del proyecto ha permitido a todos los miembros del grupo implementar su WorkItem en UVLHUB cumpliendo con las funcionalidades solicitadas, y siguiendo procesos de integración continua y despliegue continuo.

A lo largo del proceso, se ha aplicado una metodología ágil, con especial énfasis en la gestión de cambios y la calidad del código mediante el uso de herramientas como Git, pytest y sistemas CI/CD, garantizando la fiabilidad y mantenibilidad del sistema.  

### Trabajo Futuro  

Aunque la implementación de nuestro Work Items cubre los objetivos planteados, existen varias áreas de mejora y ampliación que pueden considerarse para el próximo curso:  

#### 1. Búsqueda avanzada de modelos  
- Incorporar filtros adicionales en la funcionalidad de búsqueda, como el tamaño del archivo, la fecha de creación o etiquetas personalizadas, mejorando la experiencia del usuario.  
- Optimizar la búsqueda mediante el uso de índices más avanzados.  

#### 2. Documentación y usabilidad  
- Mejorar la documentación técnica y de usuario para facilitar la adopción del sistema por parte de nuevos desarrolladores y usuarios.  
- Realizar estudios de usabilidad para identificar áreas de mejora en la interfaz gráfica.  

#### 3. Integración con nuevas herramientas  
- Extender la compatibilidad del sistema con otros formatos de modelado de características.  
- Explorar integraciones con herramientas populares en el ámbito de la ciencia abierta y el análisis de datos.  

### Conclusión Final  
El sistema entregado establece una base sólida para la gestión de modelos UVL. Las mejoras propuestas ofrecen una hoja de ruta clara para evolucionar la plataforma hacia un sistema más robusto y versátil, además al haber seguidos unos estándares y criterios en el caso de que un nuevo desarrollador tenga que integrarse en el equipo o simplemente alguien quiera ver como ha evolucionado el proyecto, podrá hacerlo de una manera más asequible.

