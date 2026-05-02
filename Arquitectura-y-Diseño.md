# Estilo arquitectónico
REST


# Patrones de diseño utilizados y Justificacion

## Patrón Builder (Creacional).
Encontramos que el patrón Builder encaja bien en el caso de Progress ya que la creación de este objeto no sale de un solo cálculo directo; este se arma poco a poco utilizando datos que vienen de diferentes partes del backend. Es posible alojar todo este proceso de creación dentro de una sola clase, que aunque en la práctica puede funcionar, no resulta correcto, ya que de esta forma se mezclarán las responsabilidades del cálculo, armado y entrega del objeto resultado.


A pesar de esto, el trabajo del controlador sigue siendo inicializar el objeto en un solo paso, recibiendo todos los atributos necesarios de una vez. Esto funciona cuando ya se cuenta con toda la información desde el inicio, cosa que no se puede prever en todos los casos, por lo cual nos apoyamos en el patrón creacional Builder.

Según GoF, la idea del patrón Builder es separar este proceso de construcción del objeto final en distintos módulos. Esto se hace con el objetivo no solo de que quede ordenado y legible el código final, sino para poder controlar cómo se arma paso a paso el objeto sin que el cliente necesariamente sepa los detalles.


En este caso esta estructura es fácil de visualizar; el controlador no crea directamente Progress. Este solo recibe los datos necesarios y delega la construcción del objeto. No obstante, esto permite hacer cambios a posteriori sin mucha dificultad. Si Progress llegara a necesitar más campos, o se requiriera cambiar cómo se calcula o presenta el mismo, no es necesario reescribir todo el flujo ya que se puede ajustar el builder a lo que se necesite, volviéndose así la solución con mayor modificabilidad; característica deseable para el sistema.
<img width="836" height="386" alt="image" src="https://github.com/user-attachments/assets/fa8984e1-f91d-4754-889a-afa33040ec75" />



## Patrón Facade (Estructural).

El patrón Facade es adecuado porque el sistema requiere interactuar con múltiples repositorios, como “Answer Repository” y “Question Repository”, desde las estrategias de estadísticas. Sin este patrón, cada estrategia tendría que inyectar y gestionar directamente todos estos repositorios, lo que generaría un alto acoplamiento y dificultaría el mantenimiento.
Al implementar Facade, se centraliza el acceso a los repositorios en una única clase, simplificando la interacción desde las estrategias. De esta forma, se oculta la complejidad relacionada con qué repositorios se utilizan y cómo se realizan las consultas, permitiendo que las estrategias se enfoquen únicamente en su lógica.


Además, el patrón mejora la escalabilidad del sistema. Si en el futuro se requiere incorporar un nuevo repositorio o modificar la forma en que se accede a los existentes, los cambios se realizan únicamente en “Statistics Repository Facade”, sin afectar las estrategias ya implementadas. Esto reduce el impacto de los cambios y facilita la evolución del sistema.
<img width="901" height="292" alt="image" src="https://github.com/user-attachments/assets/43ce6677-c688-482f-80c4-91ff1d9c3f8a" />
El diseño del patrón integra correctamente los patrones necesarios para su estructura:

Facade (Statistics Repository Facade):  Todos los request hechos por los clientes que requieren de las funcionalidades de los subsistemas pasan a través de esta clase la cual delega correctamente al subsistema adecuado que en este caso es alguno de los dos repositorios.
Subsystem ( Answer Repository, Question Repository): Los subsistemas manejan correctamente cada request hecho al facade permitiendo que se minimicen las dependencias a cada una de estas clases.


## Patrón Strategy (Comportamental).
Para las HU 12 y 13 y los problemas mencionados anteriormente, este patrón es el ideal puesto que se requiere calcular distintos tipos de estadísticas del usuario que pueden variar o hasta crecer en el futuro. Esta situación hace que el patrón sea ideal para así poder encapsular los diferentes comportamientos a través de un método común haciendo que este módulo de estadísticas sea escalable a futuro sin tener que modificar la clase central que decide qué método llamar siguiendo de esa manera el principio open/closed. Esto es deseable sobre no implementar el patrón puesto que esto generaría un alto acoplamiento a la clase del contexto al estar tener que decidir cuál cálculo utilizar además de tener la implementación dentro de ella. Así mismo se agrupan los diferentes algoritmos de cálculo del progreso para así poder ser reutilizados más adelante como un módulo funcional de estadísticas.
<img width="896" height="326" alt="image" src="https://github.com/user-attachments/assets/a4623d94-29e2-4ade-876e-f1b7542d09bf" />

En el patrón se encuentran los diferentes roles necesarios para que este funcione:
Statistics (Strategy): La clase declara una interfaz común que es soportada por todos los métodos para obtener el progreso de un usuario dependiendo del contexto que se requiera.
AnsweredQuestions, PercentageQuestionsAnswered, TotalQuestionsAnswered (Concrete Strategy): Las tres clases implementan la interfaz de Statistics para así soportar el método progress(), de esa manera se puede configurar a través de un mismo método diferentes comportamientos dependiendo de lo que requiera el usuario en el momento.
StatisticsService (Context): Brinda el contexto necesario para saber qué estrategia concreta utilizar 

# Separación de capas
Separacion por modelo vista constrolador.