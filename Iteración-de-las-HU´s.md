# Resúmenes del desarrollo de las HU´s (HU008 y HU010).
## Resumen de la desarrollado en las HU mencionadas.
Si bien en issues se pueden observar los progresos, estos se mostrarán de forma resumida acá para tener una idea general de los realizado, y no tener que ir a issues cada vez que se quiera revisar alguna de las HU.

Para la HU008: "Como miembro de la unidad de ejecutivos de la innovación UDP, quiero obtener los resúmenes recientes de los boletines para poder realizar una revisión de los mismos."

Para ello se desarrollaron las siguientes subtareas:

-Una página que accede a la base de datos, permitiendo mostrar los artículos con el resumen

-Un sistema de edición de los mismos.

En cuanto a la HU010: "Como Personal de la unidad de información quiero que, al subir un artículo, se genere un resumen de esta para poder que se pueda ver de manera simple en que consiste el artículo"

Esto se subdividió en 3 subtareas:

-Inclusión de una IA LLM, por la que se optó por el modelo Bart Large CNN de Facebook.

-Creación de un microservicio que permite encapsular la API LLM junto con el sistema de generación de resúmenes.

-Sistema de almacenamiento de resúmenes en la BD.


## Evaluación
Tomando en cuenta las pruebas diseñadas y realizadas para los resúmenes, junto con los resultados obtenidos los cuales se pueden revisar aquí: https://github.com/Elweon665/GRUPO17-2025-PROYINF/blob/main/Boletines/tests/resultados/Resumidor/1.1/detalles.md

Podemos observar que el desarrollo del resumidor ha sido prolijo tomando en cuenta el funcionamiento de las API e IA LLM escogida, en base a los resultados observamos que es capaz de generar resúmenes independientes de la longitud de los textos, junto con la traducción de los textos desde idiomas distintos del español. 

Sin embargo, las pruebas también delataron fallos a corregir en el sistema, pues las entradas vacías a la API no fueron del todo consideradas al tomar un carácter vacío como token, por lo que es necesario conocer mejor el funcionamiento de la API para observar el cómo poder abordar estos casos a futuro.

Por otro lado, dado a que se detectó que la API no fue pensada para acotar textos repetidos y que se requiere calidad en los artículos revisados, esto nos dice que es posible que se tenga que crear un sistema de medición de calidad de los mismos en base a la repetición de palabras para no solamente evitar un fallo de la API utilizada, sino también con el fin de usar artículos de calidad para los resúmenes con tal que estos abarquen la información más correcta y precisa posible.

Otro punto que nos dimos cuenta es el chaos visual de la pagina de los resúmenes, el cual afecta a la usabilidad de esta ya que da lugar a confusión, cosa que hay que mejorar.

En general y en base a las historias de usuario desarrolladas para los hitos 2 y 3 junto con sus respectivas pruebas podemos decir que se ha hecho un desarrollo consistente y que se acerca a uno de los objetivos principales del proyecto, abordando los puntos principales como el desarrollo del sistema de resúmenes, los fallos y errores a pulir, así como las dificultades en su implementación por lo que ha sido un desafió no menor.

Sin mencionar que parte de lo desarrollo ha sido la implementación y estudio de las API mencionadas anteriormente, así como la constante comprobación del funcionamiento del sistema de IA implementado para este proyecto.


## Rationale

### Hito 4
- Se ha cambiado la forma en la que se organiza la sección de administración de artículos, de modo que ahora la app/microservicio raíz Boletines sea la única que maneje las "columnas" de las url de los demás microservicios. Esto se realiza con el fin de establecer un estándar para la forma en la que se construyan las nuevas secciones de la página de forma intuitiva y fácil de expandir, por ejemplo, se establece en Boletines la url 'articles/' para la app ArticleInserter, mientras que en ArticleInserter tiene urls '', 'insert/' y 'editar/<int:pk>/', lo que significa que en la página habrán urls 'articles/', 'articles/insert/' y 'articles/editar/<int:pk>/' (donde <int:pk> corresponde al ID del artículo que se está modificando), todas manejadas por el microservicio ArticleInserter.

- Se ha reasignado la funcionalidad de manejar la página para mostrar y dar la opción de mostrar los artículos a la app ArticleInserter habiendo sido originalmente asignada a HomePage, siendo que con la nueva estructura de las url ya no hace sentido dejar que este se encargue de los encabezados principales. 

