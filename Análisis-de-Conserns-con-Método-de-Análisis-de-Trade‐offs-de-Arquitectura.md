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

1. Este _concern_ impacta en la **Escalabilidad** y **Interoperabilidad**, dado que en un futuro cercano, se espera que el sistema pueda tener la capacidad de ingresar diversas fuentes de información, y que pueda ser procesadas de manera autónoma sin la necesidad de un usuario controlando el proceso.
Este puede tener efecto en la base de datos elegido, y como los múltiples servicios del sistema acceden a ellos. (NOTA PREGUNTA CRISTOBAL, COMO ESTA DISEÑADO EL ALMACENAMIENTO DE LOS DATOS)

2. Este _concern_ afecta en el **Rendimiento** y **Usabilidad** del sistema, ya que se necesita de un mecanismo eficiente para el síntesis de información para una cantidad masiva de fuentes de información y este síntesis entregado debe ser en un formato tal que facilite su inclusión en boletines.


3. Este _concern_ es parte la **Usabilidad** del sistema, dado que el principal objetivo de estos boletines es proveer información, un fácil acceso a esta información(boletines) es esencial para que esta pueda llegar a todo el publico deseado, en caso contrario se estaría limitando el alcance.
Esto lleva a buscar una arquitectura que tengan herramientas o que permitan una manera de implementar herramientas que faciliten la visualización, acceso y difusión de boletines en diversos formatos.

# Análisis de Diseño Derivado de los _Concerns_

# Identificación de _Trade-offs_ y Riesgos Asociados
