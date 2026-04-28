# Descripción de pipelines CI/CD
Para automatizar el ciclo de vida de DEVHUB se implementaron 4 diferentes pipelines con el fin de facilitar la continua integración y desarrollo de nuestro proyecto al automatizar la compilación y despliegue en Docker del código fuente así mismo se crearon dos pipelines para facilitar la gestión de proyecto bajo la metodología SCRUM.

## Pipeline CI de código
El pipeline de Continuous Integration automatiza el proceso de validación del proyecto cada vez que se realizan cambios en el repositorio, se ejecuta cuando se hace push/pull  o pull request a las ramas principales del proyecto(main/develop). Este construye el entorno de backend con java 17 y se ejecutan las pruebas y paralelamente lo mismo con Bun para frontend.

## Pipeline CD
Este pipeline de continuous Deployment se encarga de automatizar la entrega de la aplicación, es decir, tomar el código que ya fue validado y desplegarlo en un entorno listo para su uso. Esto incluye construir contenedores, levantar servicios con Docker y verificar que la aplicación esté funcionando correctamente después del despliegue.

## Pipeline Daily Scrum
El pipeline de daily scrum tiene como finalidad automatizar la creación del issue para así los integrantes del grupo sean recordados automáticamente a través del correo electrónico y no tengan que esperar al scrum master para que cree el issue. Lo anterior facilita la inspección diaria del progreso del equipo hacia el sprint goal. 

Para implementarlo se utilizó el siguiente script que a grandes rasgos crea un issue llamado daily scrum {fecha} los días martes, miércoles y jueves a las 4 de la tarde, asignando a los miembros del equipo y proporcionando una plantilla que se puede copiar y pegar. 

## Pipeline Documentos SCRUM
De la misma manera se evidencio que las actas de reunión del sprint planning retrospective y review eran tediosas de crear semanalmente por el scrum master quitando tiempo el cual podía ser utilizado para aportar valor en otras partes del proyecto. También este pipeline permite la estandarización de plantillas  para la consistencia documental entre todos los sprints. De la misma manera al anterior pipeline este corre los días lunes y viernes a las 4 de la tarde asignando al issue a todos los integrantes del grupo y dependiendo si es lunes o viernes crear con base en las plantillas prediseñadas el sprint planning, review & retrospective. De esa manera el scrum master solo debe llenar la plantilla y asignarla al proyecto. 


# Integración continua

# Despliegue con Docker

# Gestión de entornos

# Automatización de pruebas
