# Frontend

### Tecnología utilizada
Para el frontend se usara Next.js con Bun ya que proporcioa una base moderna, rápida y estructurada para desarrollar la experiencia de usuario. Next.js es un framework de React para desarrollar aplicaciones web de alto rendimiento, combinando renderizado en servidor y en cliente para mejorar el tiempo de carga inicial y la estructura del proyecto desde el principio.

Se incorporara a Bun como runtime, es decir, como el motor que ejecuta el código JavaScript/TypeScript y administra las dependencias y los procesos para que la aplicación funcione. Fue elegido ya que genera un flujo de desarrollo más rápido, instala dependencias más rápido, compila más rápido, recarga en caliente más rápido, ademas de adaptarse al backend y a la base de datos de manera eficiente.


### Responsabilidades
Proveer la interfaz de usuario interactiva.

Consumir la API REST del backend mediante peticiones HTTP.

Gestionar el enrutamiento del lado del cliente mediante Next.js.

# Backend

### Servicios

Implementan la lógica de negocio para la gestión de usuarios, preguntas, evaluaciones y resultados.
Exponen los endpoints HTTP que reciben y responden a las peticiones del frontend.
     
### Controladores

Exponen los endpoints HTTP que reciben y responden a las peticiones del frontend.

### Lógica de negocio

Procesa las respuestas de los usuarios, calcula puntuaciones, recomienda áreas de mejora y gestiona el catálogo de preguntas técnicas.


#  Base de Datos

### Motor de BD
Como motor de la base de datos fue eligido MongoDB ya que es una una base de datos de documentos que ofrece una gran escalabilidad, flexibilidad, y un modelo de consultas e indexación avanzado.

### Modelo de datos

Esquema flexible basado en documentos BSON, ideal para la naturaleza variable de:
-Preguntas técnicas, que pueden tener diferentes formatos, tal como opción múltiple, código, texto,etc.
-Respuestas de usuarios.
-Perfiles de usuario con diferentes atributos.

### Relaciones

Se manejan mediante documentos embebidos para datos que siempre se consultan juntos por ejemplo como opciones dentro de una pregunta.

El purto que se esta manejando en la base de datos es el Puerto 27017, el cual es el estandar para MongoDB


# Automatización

### GitHub Actions
GitHub Actions es una herramienta de integración y despliegue continuo (CI/CD) que permite automatizar tareas dentro de un repositorio de GitHub. El flujo de trabajo se basa en un archivo YAML en el que se definen las acciones que se deben ejecutar cuando ocurren determinados eventos.

### SonarQube
SonarQube es una plataforma de análisis estático de código que permite evaluar la calidad del software, teniendo diversas funciones de analizar el código para detectar:
-bugs
-vulnerabilidades de seguridad
-duplicación de código
-problemas de mantenibilidad

### Docker
Docker es una plataforma que permite empaquetar una aplicación y sus dependencias en contenedores, garantizando que el software funcione igual en cualquier entorno, evita problemas de configuración y facilita el despliegue de la aplicación.
