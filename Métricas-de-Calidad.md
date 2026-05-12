# Resultados de SonarQube
Un elemento de SonarQube al tener en cuenta es el código duplicado que en DevHub resulta que ha disminuido con el tiempo al tener una disminución del 54.6% con respecto a sprints pasados, sin embargo el ámbito de la duplicación sigue estando presente en devhub dejando actualmente un 6.6% de duplicación cuando debería ser <3% esto siendo reflejado en la Figura 47 la duplicación general del código siendo un problema persistente desde el inicio para el backend de DevHub. 
<img width="376" height="292" alt="image" src="https://github.com/user-attachments/assets/60e26188-d683-47ce-9ea1-d3184478443b" />

Del mismo modo al hacer un análisis más profundo de este problema con SonarQube se muestra que entre más código se escribe sobre todo en los DTO dado que siguen todos una estructura similar en código y también se presenta bastante en las clases del modelo con los constructores y demás métodos que son muy parecidos en línea de código.

Además de la duplicación de código se encontraron diferentes problemas de mantenibilidad conocidos como code smells que a pesar de no ser fallos en el código mantenerlos hace que se puedan generar problemas a futuro. Entre ellos el problema más recurrente tiene relación con el número de parámetros en constructores y métodos.
<img width="347" height="432" alt="image" src="https://github.com/user-attachments/assets/4c04d0d3-6f20-4979-9563-d64ef25604bd" />

# Cobertura de pruebas
Respecto a la cobertura de pruebas, se realizó un análisis mediante las herramientas de integración y calidad del proyecto con el objetivo de identificar qué porcentaje del código implementado está siendo validado mediante pruebas automatizadas.

La cobertura de pruebas resulta fundamental debido a que permite medir el nivel de confiabilidad del sistema y detectar módulos que aún no cuentan con validaciones suficientes, especialmente en funcionalidades críticas del backend de DevHub.

Durante los diferentes sprints se evidenció un aumento progresivo en la implementación de pruebas unitarias y de integración, principalmente sobre los servicios y controladores principales del sistema. Sin embargo, aún existen componentes con baja cobertura, especialmente en clases DTO, modelos y algunos flujos excepcionales que no han sido completamente contemplados en los casos de prueba.

Esto representa un posible riesgo de mantenibilidad y aparición de errores futuros, ya que cambios en dichas secciones del código podrían generar comportamientos inesperados sin ser detectados automáticamente.

# Estado del proyecto por sprint
