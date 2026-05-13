# Lean Canvas
Lean canvas usado como plantilla para estructurar de manera mas viable la idea del proyecto.
<img width="1245" height="728" alt="image" src="https://github.com/user-attachments/assets/dfafd740-bc94-4728-a195-95035a3f9591" />


# Casos de Uso / Historias de Usuario

### HU1: Como estudiante o profesional, quiero registrarme en la plataforma para poder acceder a las funcionalidades de práctica.
Criterios de aceptación

Existe un formulario de registro que solicita nombre, apellido, contraseña, correo, preferencias y usuario

El sistema debe verificar que el correo sea único

El sistema debe verificar que la contraseña cumpla con la política mínima de seguridad definida


### HU2: Como usuario registrado, quiero iniciar sesión para acceder a mi perfil y prácticas.
Criterios de aceptación

Existe un formulario de inicio de sesión con correo y contraseña

La contraseña introducida se compara con el hash almacenado, donde la autenticación falla si no coincide

Tras autenticación se crea una sesión válida


### HU03: Como administrador, quiero poder agregar preguntas de la base de datos para mantener el banco de preguntas actualizado.
Criterios de aceptación

El sistema debe permitir asignar la pregunta a una categoría específica

El sistema debe permitir definir el nivel de dificultad (fácil, medio, difícil)

El sistema debe impedir agregar preguntas duplicadas


### HU04: Como administrador de DevOps, quiero que las contraseñas de los usuarios estén protegidas, para garantizar la seguridad de la información almacenada en la DBS de la plataforma.
Criterios de aceptación

Si un usuario no autenticado intenta acceder, debe ser redirigido al inicio de sesión.

Solo usuarios autenticados pueden acceder a esta funcionalidad.

El sistema debe mostrar una lista visible de categorías disponibles.

El usuario debe poder seleccionar una categoría.

El sistema no debe mostrar preguntas de otras categorías.

El sistema debe mostrar un mensaje informativo en caso de seleccionar una categoría en la que no existan preguntas todavía.


### HU05: Como usuario registrado de DevHub Quiero visualizar preguntas organizadas por categoría tecnológica Para 
practicar específicamente en el área que quiero mejorar.
Criterios de aceptación

Si un usuario no autenticado intenta acceder, debe ser redirigido al inicio de sesión.

Solo usuarios autenticados pueden acceder a esta funcionalidad.

El sistema debe mostrar una lista visible de categorías tecnológicas disponibles.

Cada categoría debe mostrarse con su nombre correspondiente.

El sistema debe mostrar un mensaje informativo si no existen categorías disponibles.


### HU06: Como usuario registrado de la plataforma Devhub Quiero filtrar preguntas/ejercicios por nivel (básico, intermedio, avanzado) Para practicar según mi nivel actual y mejorar mis habilidades.
Criterios de aceptación

El sistema deberá mostrar todas las preguntas/ejercicios de acuerdo al criterio seleccionado.

El sistema debe recibir la respuesta del usuario.

El sistema debe mostrar la respuesta correcta al ejercicio.

Si no hay preguntas/ejercicios, deberá mostrarse un mensaje informativo.

El sistema deberá registrar los ejercicios realizados.


### HU07: Como usuario de Devhub Quiero que la plataforma cargue rápido y sin demoras, incluso cuando haya muchos usuarios conectados al mismo tiempo Para navegar en la página de forma fluida, sin interrupciones ni frustración.
Criterios de Aceptación

El usuario puede visualizar una lista de preguntas de práctica disponibles en la plataforma.

El usuario puede seleccionar una pregunta y acceder a su enunciado completo.

La pregunta debe mostrar claramente su contenido y cualquier información adicional necesaria para responderla.

El sistema debe cargar la pregunta correctamente cuando el usuario la seleccione.


### HU08: Como usuario activo de la plataforma Quiero que el sistema esté disponible en todo momento Para poder acceder a mis prácticas y simulaciones sin interrupciones.
Criterios de Aceptación

El usuario puede ingresar una respuesta a una pregunta de práctica.

El sistema permite enviar la respuesta una vez el usuario la haya completado.

El sistema registra la respuesta del usuario para su posterior evaluación.

El usuario recibe una confirmación de que su respuesta fue enviada correctamente.


### HU09: Como usuario, quiero ver la respuesta correcta de una pregunta después de responderla para comparar mi resultado y aprender de mis errores.
Criterios de Aceptación

El usuario puede visualizar la respuesta correcta de la pregunta.

El sistema muestra la respuesta correcta después de que el usuario haya enviado su respuesta.

La respuesta correcta se presenta de forma clara junto con la pregunta correspondiente.

El sistema carga correctamente la información de la respuesta desde la base de datos.


### HU10: Como usuario, quiero agregar una reseña a la pregunta para compartir mi opinión.
Criterios de Aceptación

El usuario puede escribir una reseña asociada a una pregunta.

El sistema permite guardar la reseña en la base de datos.

El sistema valida que la reseña no esté vacía antes de enviarla.

La reseña se muestra de forma clara junto con la pregunta correspondiente.

### HU11: Como usuario, quiero visualizar las reseñas de una pregunta para conocer las opiniones y comentarios de otros usuarios sobre la pregunta.
Criterios de Aceptación

El usuario puede ver una lista de reseñas asociadas a una pregunta.

El sistema muestra todas las reseñas disponibles para la pregunta seleccionada.

Cada reseña muestra su contenido de forma clara.

Las reseñas se cargan correctamente desde la base de datos.

El sistema muestra un mensaje si no existen reseñas para la pregunta.


### HU12: Como usuario, quiero ver el listado de preguntas que ya he respondido, para ver que temas ya he abarcado.
Criterios de Aceptación

El usuario puede ver un listado de todas las preguntas que ha respondido

El sistema muestra únicamente las preguntas respondidas por el usuario

El listado muestra el enunciado, categoría y dificultad de las preguntas contestadas

El listado muestra el estado actualizado cada vez que el usuario acede a la lista


### HU13: Como usuario, quiero ver cuántas preguntas he respondido sobre el total de preguntas para evidenciar mi progreso.
Criterios de Aceptación

El usuario puede ver el numero de preguntas que ha respondido hasta el momento

El sistema muestra el total de preguntas disponibles en la plataforma

El progreso se presenta como una relación entre preguntas respondidas y totales

Los datos mostrados corresponden únicamente a un usuario

El indicador de progreso se actualiza correctamente cada vez que el usuario accede a la vista

El sistema maneja correctamente el caso en que el usuario no haya respondido ninguna pregunta


### HU14:Como usuario, quiero ganar puntos cada vez que respondo una pregunta correctamente dependiendo su dificultad, para que mi esfuerzo se vea reflejado de manera justa en mi progreso.
Criterios de Aceptación

El sistema asigna puntos al usuario únicamente cuando responde una pregunta correctamente

El sistema otorga una mayor cantidad de puntos a preguntas de mayor dificultad

El sistema diferencia claramente entre niveles de dificultad (por ejemplo: fácil, medio, difícil)

El puntaje del usuario se actualiza automáticamente después de cada respuesta correcta

El sistema garantiza que no se asignen puntos por respuestas incorrectas

El cálculo de puntos es consistente y se aplica correctamente en todos los casos


### HU15: Como usuario, quiero visualizar mi puntaje total acumulado en mi perfil, para llevar un seguimiento claro de mi progreso dentro de la plataforma.
Criterios de Aceptación

El sistema muestra el puntaje total acumulado del usuario en su perfil

El puntaje mostrado corresponde a la suma de puntos obtenidos por respuestas correctas

El puntaje se actualiza automáticamente cuando el usuario gana nuevos puntos

El usuario puede acceder a su perfil y visualizar su puntaje sin errores

El sistema garantiza que el puntaje mostrado es consistente con los datos almacenados


### HU16: Como usuario, quiero consultar un ranking de usuarios ordenado por puntaje, para compararme con otros y motivarme a mejorar mi desempeño.
Criterios de Aceptación

El sistema muestra un ranking de usuarios ordenado de mayor a menor según su puntaje

El ranking muestra el nombre del usuario y su puntaje total

El ranking se actualiza automáticamente cuando los puntajes cambian

El usuario puede acceder al ranking desde la interfaz sin errores

El sistema garantiza que el orden del ranking refleja correctamente los puntajes almacenados


### HU17: Como usuario quiero poder ver la pantalla de home para iniciar mi recorrido por devhub.
Criterios de Aceptación

El sistema muestra la pantalla de home al usuario cuando accede a la aplicación

La pantalla de home presenta las opciones principales de navegación de DevHub

El usuario puede acceder a las secciones principales desde el home sin errores

La pantalla de home se carga correctamente con todos sus elementos visuales

El sistema garantiza que el home es el punto de entrada principal de la aplicación


### HU18: Como usuario quiero poder comentar en la comunidad para compartir mi experiencia.
Criterios de Aceptación

El sistema permite al usuario escribir y publicar un comentario en la comunidad

El comentario se muestra correctamente en la sección de comunidad tras ser publicado

El usuario solo puede comentar si está autenticado

El sistema valida que el comentario no esté vacío antes de publicarlo

El comentario muestra el nombre del usuario y la fecha de publicación

El usuario puede visualizar los comentarios de otros usuarios en la comunidad


### HU19: Como usuario quiero poder ver los comentarios de la comunidad para ver las experiencias de los demás.
Criterios de Aceptación

El sistema muestra la lista de comentarios de la comunidad al usuario

Los comentarios se muestran ordenados por fecha de publicación

Cada comentario muestra el nombre del usuario y la fecha en que fue publicado

El usuario puede acceder a la sección de comunidad sin errores

El sistema garantiza que los comentarios se cargan correctamente desde la base de datos

El usuario no necesita estar autenticado para visualizar los comentarios


### HU20: Como usuario quiero poder ver las preguntas frecuentes para solucionar mis dudas acerca de la plataforma.
Criterios de Aceptación

El sistema muestra la lista de preguntas frecuentes al usuario

Cada pregunta frecuente muestra su respectiva respuesta

El usuario puede acceder a la sección de preguntas frecuentes sin errores

El usuario no necesita estar autenticado para visualizar las preguntas frecuentes

La sección se carga correctamente con todos sus elementos visuales

El sistema garantiza que las preguntas frecuentes están actualizadas y son relevantes


### HU21: Como usuario quiero recibir notificaciones cuando alguien responde a mi comentario para estar al tanto de las interacciones en las preguntas que he comentado.
Criterios de Aceptación

El sistema notifica al usuario cuando otro usuario responde directamente a su comentario

La notificación indica quién respondió y en qué pregunta/hilo ocurrió

El usuario puede ver sus notificaciones desde un panel o ícono de notificaciones

El usuario puede acceder a la respuesta directamente desde la notificación

Solo se notifica al autor del comentario original, no a terceros


### HU22: Como usuario quiero reaccionar a un comentario para expresar mi opinión de forma rápida sin necesidad de escribir una respuesta.
Criterios de Aceptación

El usuario autenticado puede agregar una reacción a cualquier comentario

El sistema muestra el conteo de reacciones visible para todos los usuarios

El usuario puede quitar su reacción si ya la había aplicado

El usuario no autenticado puede ver las reacciones pero no puede reaccionar; el sistema le solicita iniciar sesión

Cada usuario solo puede tener una reacción por comentario


### HU23: Como administrador quiero destacar un comentario para que todos en la comunidad lo vean.
Criterios de Aceptación

El administrador puede marcar y desmarcar cualquier comentario como destacado

Los comentarios destacados se muestran con un indicador visual diferenciado

Solo usuarios con rol administrador pueden destacar comentarios; otros roles no ven esta opción

Los comentarios destacados aparecen en una posición prioritaria dentro del hilo

El sistema permite más de un comentario destacado por hilo si el admin lo decide


### HU24: Como usuario quiero ver los comentarios más populares para encontrar rápidamente las experiencias y respuestas más valoradas por la comunidad.
Criterios de Aceptación

El sistema ofrece una opción para ordenar los comentarios por popularidad además del orden por fecha

La popularidad se calcula en base a las reacciones recibidas por cada comentario

El usuario puede alternar entre "más recientes" y "más populares" sin recargar la página

El orden por popularidad está disponible tanto para usuarios autenticados como no autenticados

Los comentarios se muestran correctamente reordenados al seleccionar la opción de más populares


### HU25: Como usuario quiero poder editar mis comentarios para hacer correcciones o agregar información
Criterios de Aceptación

El sistema permite editar un comentario únicamente al usuario que lo creó

El comentario editado muestra una indicación visible de que fue modificado (ej: "editado")

El usuario puede editar el contenido del comentario sin necesidad de recargar la página

La edición está disponible solo para usuarios autenticados que sean autores del comentario

El contenido actualizado se refleja correctamente tras guardar los cambios

El sistema valida que el comentario editado no esté vacío antes de guardar


### HU26: Como administrador quiero borrar u ocultar comentarios para evitar comentarios ofensivos o con contenido inapropiado
Criterios de Aceptación

Solo los usuarios con rol de administrador pueden borrar u ocultar comentarios

El administrador puede elegir entre dos acciones: eliminar permanentemente u ocultar el comentario

Un comentario oculto deja de ser visible para los demás usuarios pero se conserva en el sistema

El administrador puede ver los comentarios ocultos y restaurarlos si lo considera necesario

La acción se realiza sin necesidad de recargar la página

El sistema solicita confirmación antes de eliminar un comentario permanentemente


### HU27: Como administrador quiero acceder a las funcionalidades de administrador para gestionar DEVHUB
Criterios de Aceptación

Solo los usuarios con rol de administrador pueden acceder al panel de administración

El administrador accede al panel desde un enlace o sección visible solo para su rol

El panel muestra las funcionalidades disponibles de gestión (usuarios, comentarios, publicaciones, etc.)

Si un usuario sin rol de administrador intenta acceder, el sistema le deniega el acceso

El acceso al panel está protegido tanto en frontend como en backend

La sesión del administrador sigue las mismas reglas de autenticación que el resto de usuarios


### HU28: Como usuario del sistema Quiero que se corrijan los errores identificados Para poder utilizar la aplicación de manera estable, segura y sin fallos
Criterios de aceptación

Los bugs reportados deben ser reproducibles en un entorno de prueba.

Cada error debe ser corregido sin afectar otras funcionalidades del sistema.

El sistema debe funcionar correctamente después de aplicar las correcciones.

No deben presentarse nuevamente los errores previamente solucionados (pruebas de regresión).

Los errores críticos deben ser priorizados y corregidos antes del despliegue.


### HU29: Cómo usuario quiero que las preguntas un tiempo máximo de respuesta para simular el tiempo límite de una entrevista
Criterios de aceptación

Cada pregunta debe tener un temporizador visible para el usuario.

El tiempo máximo de respuesta debe ser configurable.

Al finalizar el tiempo, la pregunta debe cerrarse automáticamente.

El sistema debe registrar si el usuario respondió dentro o fuera del tiempo.

El cambio de pregunta debe realizarse automáticamente al agotarse el tiempo.


### HU30: Como usuario quiere poder borrar mi cuenta para eliminar mi información de la base de datos si no me gusto la aplicación
Criterios de aceptación

El usuario debe poder solicitar la eliminación de su cuenta desde la aplicación.

El sistema debe solicitar confirmación antes de eliminar la cuenta.

Todos los datos personales del usuario deben ser eliminados de la base de datos.

La cuenta no debe poder ser recuperada después de su eliminación.

El sistema debe cerrar la sesión del usuario una vez eliminada la cuenta.


### HU31: Como usuario registrado, quiero cambiar mi contraseña mediante un código enviado por SMS, para recuperar el acceso a mi cuenta de forma segura.
Criterios de aceptación

El usuario puede solicitar el cambio desde "Olvidé mi contraseña" eligiendo la opción por SMS.

El sistema envía un código OTP de 6 dígitos al número de teléfono registrado via Twilio.

El código tiene una vigencia de 5 minutos y es de un solo uso.

Si el código es válido, el usuario puede establecer una nueva contraseña.

Si el código es incorrecto o ha expirado, el sistema muestra un mensaje de error con opción a reenviar.

Tras 3 intentos fallidos, el código se invalida automáticamente.

Al cambiar la contraseña exitosamente, el sistema redirige al login con un mensaje de confirmación.


### HU32: Como administrador de DevHub Quiero que la plataforma cumpla con los estándares de test de código Para garantizar la calidad, estabilidad y mantenibilidad del software
Criterios de aceptación

El proyecto debe contar con pruebas unitarias para los módulos principales usando JUnit.

El proyecto debe contar con pruebas de integración para los flujos críticos.

Los mocks y dependencias deben ser gestionados con Mockito.

La cobertura de código debe alcanzar un mínimo del 80%.

Los tests deben ejecutarse automáticamente en cada pull request.

Ningún pull request puede ser mergeado si los tests fallan.

Los resultados de los tests deben ser visibles en el pipeline de CI/CD.


### HU33: Como administrador de DevHub Quiero generar un postmortem de la plataforma Para documentar lecciones aprendidas y asegurar la continuidad del proyecto tras su vida útil
Criterios de aceptación

El administrador debe poder generar un documento postmortem desde la plataforma.

El postmortem debe incluir un resumen del ciclo de vida del proyecto.

El postmortem debe documentar los incidentes, errores y decisiones técnicas relevantes.

El postmortem debe incluir lecciones aprendidas y recomendaciones para futuros proyectos.

El documento debe poder ser exportado en formato PDF o similar.

El postmortem debe quedar almacenado y accesible para el equipo.

