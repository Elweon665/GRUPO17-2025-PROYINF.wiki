# Identificación de _Concerns_
Se han podido identificar al menos tres _concerns_ del Stakeholder:

1. "El sistema debe poder recopilar una gran cantidad de fuentes confiables de información agrícola de manera automática."

Este _concerns_ indica que el sistema debe manejar muchas fuentes, y con ello muchos datos de información, como lo que son artículos, patentes, boletines, etc, de manera automática.

2. "El sistema necesita crear resúmenes automáticos de los artículos recopilados de manera que facilite el uso de estos para cumplir con la entrega de boletines."

Este _concerns_ explica la necesidad de automatizar los resúmenes de las fuentes obtenidas para permitir una inclusión mas fluida y eficiente de estos. Por lo que el sistema debe ser eficiente y rápido en procesar la información de la fuentes para que estas estén disponibles para el uso.

3. "Los boletines deben ser de fácil acceso en la página web."

Este _concerns_ muestra que los boletines debe ser de fácil acceso en algún parte de la página web, eso indica que sin importar la experiencia del usuario final del sistema, este debe ser capaz de encontrar los boletines publicados.

# Impacto de _Concerns_ en la Arquitectura

Los _concerns_ encontrados previamente tienen un impacto en los atributos de calidad y la arquitectura del sistema, se presentan en el mismo orden anterior:

1. Este _concern_ impacta en la **Escalabilidad** y **Interoperabilidad**: Dado que en un futuro cercano, se espera que el sistema pueda tener la capacidad de ingresar diversas fuentes de información, en diferentes frameworks y estándares, y que pueda ser procesadas de manera autónoma sin la necesidad de un usuario controlando el proceso. Este puede tener efecto en la base de datos elegido, y como los múltiples servicios del sistema acceden a ellos. Es necesario que estos puedan almacenar grandes cantidades de datos de diferentes formatos, tanto de APIs públicas como privadas.

2. Este _concern_ afecta en el **Rendimiento** y **Usabilidad** del sistema, ya que el sistema debe crear los resúmenes de una cantidad masiva de información de distintas fuentes almacenado en las base de datos, por lo que se debe elegir una API suficiente robusta, eficiente y eficaz para ello. Esto también afecta en como la información pueda ser accedida y seleccionada. Haciendo que sea necesario elegir un framework de front-end que pueda cumplir con las vistas al usuario.

3. Este _concern_ es parte la **Usabilidad** del sistema, dado que el principal objetivo de estos boletines es proveer información, un fácil acceso a esta información (boletines) es esencial para que esta pueda llegar a todo el publico deseado, en caso contrario se estaría limitando el alcance.
Esto lleva a buscar una arquitectura que tengan herramientas o que permitan una manera de implementar herramientas que faciliten la visualización, acceso y difusión de boletines en diversos formatos.

# Análisis de Diseño Derivado de los _Concerns_

A partir de los tres _concerns_ podemos ver que como la solución tecnológica busca encontrar resolver las problemáticas:

1. La solución implementa una librearía de Web-Scraping de acceso público, pudiendo acceder, mediante etiquetas HTML, al contenido de noticias presente en estas. Una vez obtenido la data, son almacenado en la base de datos traído por el Framework. Sin embargo, la solución no muestra forma de un mejor escalamiento, dado que para agregar una nueva fuente, es necesario indicar los sectores de la información para ser extraído, siendo estos cambios realizado en código. Se propone agregar a la implementación alguna manera de realizar el procedimiento de añadir nuevas fuentes por interfaz de usuario, si no también la posibilidad de cargar datos externos mediante archivos estándar como JSON.

2. Dado que este _concern_ va por la generación de boletines, nuestro diseño es usar una API de LLM gratuita, por lo que permite logra automatizar en cierta medida la creación de resúmenes. Sin embargo, este no es el más eficiente ni eficaz, puede producir errores y tarda varios minutos para generar un solo resumen según algunas pruebas. Para el lado de la usabilidad, el diseño permite desplegar en una vista los resúmenes, permitiendo ser editados, descartados o regenerados.

3. En el diseño posee un lugar preparado para desplegar los boletines siguiendo alguna estructura básica de MVC, sin embargo, no es suficiente para lograr un alto estándar de usabilidad. Se propone que el diseño aborde más implementaciones no funcionales, como por ejemplo elegir una correcta combinación de colores, imágenes y títulos más grandes para ser mejor identificado, e incluso la posibilidad de presentar un buscador de boletines. Permitiendo que ciertos boletines sean mucho más fáciles de encontrar.

# Identificación de _Trade-offs_ y Riesgos Asociados

1. Para una implementación más sencilla y automática de poder ingresar nuevas fuentes de información se puede usar una interfaz usuaria sencilla mediante un sistema de formularios otorgados por la API Django, el cual permite ingresar una URL como fuente de información, vincularlo de alguna forma con el sistema de webscrapping para verificar que la fuente ingresada tiene relación con el tópico de los boletines y resúmenes de la página, con tal de filtrar las fuentes y que no se "colen" aquellas que no tengan relación alguna con los temas manejados en la página, y de pasar "las pruebas" ser añadida a la base de datos. Uno de los riegos asociados al este trade-off es la posibilidad de que el sistema detecte que la fuente tenga que ver con el tópico, pero a su vez está la posibilidad de que esta contenga información falsa, imprecisa o añeja, por lo que algunas "manualeidades" como la revisión individual de las fuentes sigan presentes.

2. Para un mejor rendimiento en la generación de resúmenes está la opción de usar LLM pagadas en nube como la API de chatGPT, los cuales tienen acceso a mucho más poder de computación comparado a usar un modelo local, pero los precios de estos servicios se rigen por la cantidad de tokens utilizados, con la cantidad de data que se desea resumir podría llegar a costos prohibitivos.

3. 