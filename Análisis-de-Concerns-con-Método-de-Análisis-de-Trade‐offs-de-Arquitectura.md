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

1. Al mejorar la implementación base con nuevas formas de agregar muchas fuentes logra mejorar el escalamiento de la solución, pero a la costa de aumentar la complejidad del programa, dado que es necesario que sea compatible con diferentes fuentes, siendo a veces participar directamente en el código. El riesgo asociado a la solución puede ser en el peor de los casos todas las fuentes a ingresar tengan que ser de manera manual, incrementando el costo en tiempo para agregar nuevas fuentes.

2. Para un mejor rendimiento en la generación de resúmenes está la opción de usar LLM pagadas en nube como la API de chatGPT, los cuales tienen acceso a mucho más poder de computación comparado a usar un modelo local, pero los precios de estos servicios se rigen por la cantidad de tokens utilizados, con la cantidad de data que se desea resumir podría llegar a costos prohibitivos, también, dado que el servicio está en la nube, estos sistemas externos pueden desconectase o dejar de entregar servicio, obligando a que se tenga que implementar otro servicio diferente. Aunque bajo la solución implementada, los riesgos asociados a una LLM siguen, tales como una mala interpretación.

3. Lograr mejorar la usabilidad en el despliegue de los boletines, significa realizar mas implementaciones no funcionales, como sería cambios de colores, traducción, imágenes, text-to-speach, ect. Sin embargo, eso llevaría a necesitar enviar más datos desde el servidor al momento de cargar la página, y con ello aumentar los tiempos de carga a los usuarios finales. Los riesgos de este trade-off sin embargo son menores, como por ejemplo, es posible que a un gran volumen se usuarios conectados a la vez, el servidor lleve una mayor carga, afectando el rendimiento general, pero dado por el contexto se cree que es muy poco probable que pase la situación.

## Evaluación de la arquitectura en base a los trade-off

Evaluación de la primera concern: En base a lo que se ha implementado hasta el momento podemos observar que evidentemente se debe abordar el aumento en la complejidad en la estabilidad del programa, además de asegurarnos de que el sistema soporte las distintas fuentes que se puedan colocar, pues en la arquitectura del trade-off esto puede implicar (por ejemplo) desde el ingreso de una URL valida y relacionado con el tópico de la página, así como el ingreso de artículos completos en formato pdf. Actualmente la arquitectura de la página permite la inserción de un formulario de texto, pero por el lado de los pdf se debe adaptar la misma para poder crear el sistema de subida requerido por el trade-off además de asegurar su compatibilidad sin "meter mano" en el código. Por lo que la arquitectura del proyecto puede aumentar si se considera lo anterior y así además se desea implementar un sistema de verificación (El cual es manual hasta el momento)

En cuanto a la segunda concern; la arquitectura actual de la página y el funcionamiento de la generación de resúmenes admite la inclusión de un modelo más avanzado como la API LLM de GPT, y su implementación no sería realmente complicado por la forma en la que la LLM actual fue "instalada" en el back-end de la página, pues la arquitectura del proyecto es flexible por ese lado, no al punto de llegar e "instalar" pero si permite una migración (teórica) hacia al otro sistema, independiente de los costos del mismo (Lo cual es un aspecto aparte a considerar).

Evaluación de la tercera concern: El enfoque mencionado por el trade-off nos indica que en su arquitectura se deberá trabajar con herramientas de diseño dentro del front-end del proyecto en cuanto a diseño, imágenes, decoración etc. Lo cual se puede lograr con la integración de elementos en CSS (Por dar un ejemplo). En lo que respecta a funciones adicionales como el text-to-speech, traducción, etc. Requiere una implementación interna dentro del código el cual en su arquitectura actual no es tan flexible en cuanto a la implementación de ese último tipo de herramientas se refiere, pues requiere que dichas funciones se integren desde 0 sobre todo considerando el enfoque actual del proyecto.
 
En cuanto al aumento de los datos enviados observamos que esto requiere que la arquitectura del trade-off tome en cuenta las capacidades de la base de datos y del servidor, considerando sus capacidades técnicas con tal de lograr el enfoque de aumentar lo menos posible los tiempos de carga, lo que puede ser critico si se albergan una cantidad altísima de usuarios en la página.