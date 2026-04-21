# Diagrama de clases
<img width="2632" height="902" alt="Clases" src="https://github.com/user-attachments/assets/629235a9-64e3-43f9-bdc1-b80ecda7d10f" />

El diagrama de clases muestra la estructura completa del sistema DevHub a nivel de código, evidenciando cómo se organizan y relacionan entre sí las diferentes clases, interfaces, y entidades que componen el backend junto con sus atributos y métodos, así como las relaciones de herencia, implementación y asociación entre ellas. A través de este diagrama es posible entender cómo está organizado el sistema a nivel de POO, identificando las entidades principales como el usuario, las preguntas, las respuestas, los comentarios y las reseñas, así como los roles y responsabilidades que cumple cada una de estas clases dentro del sistema. Además, el diagrama refleja la aplicación de los patrones de diseño mencionados anteriormente, evidenciando cómo estos estructuran y organizan la lógica del backend de manera modular, escalable y fácil de visualizar.

# Diagrama de base de datos
<img width="725" height="636" alt="image" src="https://github.com/user-attachments/assets/7ffbdb92-4ddc-4771-9da9-6904d30c1bec" />

El diagrama de base de datos permite evidenciar la persistencia de los datos en DevHub a través de un modelo no relacional, por lo que, como su nombre lo indica no existen relaciones entre las colecciones, sino que en su lugar se guardan datos concretos que se necesiten de otras colecciones como questionEd en el caso de la colección reviews y answers, además, se evidencian los tipos de datos como numérico, booleano, entre otros.

# Diagrama de componentes
<img width="1200" height="797" alt="image" src="https://github.com/user-attachments/assets/a81a101d-a318-4c79-9afb-120f74605afb" />

En el diagrama de componentes se muestra la arquitectura del sistema DevHub, donde el frontend está organizado en módulos de: autenticación, estadísticas, preguntas, home y componentes reutilizables (como el navbar), todos conectados al componente principal que gestiona la navegación(app/router). Estos módulos interactúan mediante interfaces y consumen los servicios del backend desarrollado en Spring Boot, el cual expone distintos endpoints para autenticación, manejo de preguntas, estadísticas y ranking. El diagrama refleja una estructura desacoplada que separa la lógica de presentación del frontend y la lógica de negocio del backend, facilitando el mantenimiento y la escalabilidad del sistema.

# Diagrama de despliegue
<img width="3249" height="850" alt="DiagramaDespliegue" src="https://github.com/user-attachments/assets/704f838a-b453-468a-9633-8b2134369786" />

Este diagrama de despliegue muestra cómo está organizada y distribuida la aplicación a nivel de infraestructura. En primer lugar, el sistema está dividido en tres partes principales: el frontend, el backend y la base de datos. Cada una cumple una función específica dentro de la aplicación.
El frontend, que corre en un contenedor Docker, es la parte con la que interactúa el usuario. Aquí se manejan las rutas, las conexiones con la API y los componentes visuales. Se comunica con el backend a través de HTTP mediante el puerto 8080. A su vez, el backend también desplegado en Docker, contiene toda la lógica del sistema. Está organizado en varios módulos que se encargan de diferentes responsabilidades, como el manejo de datos, la lógica de negocio, la seguridad y la comunicación con la base de datos. Por lo tanto, esta separación en módulos permite que el sistema sea más ordenado, escalable y fácil de mantener. Además, es el encargado de recibir las solicitudes del frontend y procesarlas antes de interactuar con la base de datos.
Por otro lado, la base de datos está en MongoDB Atlas y almacena la información principal del sistema en diferentes colecciones (users, comments, questions, etc.). Cabe resaltar que el backend se conecta a esta mediante una conexión TCP usando el puerto 27017, el cual es el puerto estándar de MongoDB.

Finalmente, como se puede evidenciar, el diagrama resalta cómo se comunican estos componentes entre sí mediante puertos específicos, mostrando una arquitectura distribuida donde cada parte cumple un rol claro dentro del sistema.


# Diagramas de comunicación (EBC)
