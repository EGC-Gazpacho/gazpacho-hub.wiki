# Gazpacho-hub
Grupo 2
Curso escolar: 2024/2025
Asignatura: Evolución y gestión de la configuración
## Miembros del grupo:
Borrego Angulo, Hugo
Duque Colete, Rafael
Martínez Reviriego, Andrés
Rodríguez Reina, Javier
Romero Sánchez, Rúben
## Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues |     Work Item     |
|:------------------:|:-----:|:-------:|:---:|:----:|:------:|:-----------------:|
| Borrego Angulo, Hugo  | HH    | XX      | YY  | ZZ   | II     | **24-Download all datasets:** crear botón para descargar todos los datasets del respositorio|
| Duque Colete, Rafael  | HH    | XX      | YY  | ZZ   | II     | **5-Select backup database:** realizar backup del dataset a github |
| Martínez Reviriego, Andrés | HH    | XX      | YY  | ZZ   | II     | **14-Search queries:** explorar modelos y poder descargarlos |
| Rodríguez Reina, Javier  | HH    | XX      | YY  | ZZ   | II     | **34-Dashboard:** mostrar estadísticas de datasets y usuarios |
| Romero Sánchez, Rúben  | HH    | XX      | YY  | ZZ   | II     | **38-Remember my password:** restablecer la contraseña del usuario  |
| TOTAL              | tHH   | tXX     | tYY | tZZ  | tII    | N/A |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Horas: número de horas empleadas en el proyecto
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
El equipo gazpacho-hub-2 se ha integrado con el equipo gazpacho-hub-1 utilizando el mismo repositorio y compartiendo el acta fundacional para así realizar un proyecto más completo, aspirando a la máxima nota posible y aprendiendo los métodos de integración y despliegue continuo en un entorno más complejo.

# Resumen ejecutivo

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

Ciclo de Vida de un Cambio: De la Propuesta a la Producción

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

chore: eliminar workflow redundante de DockerHub.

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
