# Identificación de _Concerns_
Se han podido identificar al menos tres _concerns_ del Stakeholder:

1. "El sistema debe poder recopilar una gran cantidad de fuentes confiables de información agrícola de manera automática."

Este _concerns_ indica que el sistema debe manejar muchas fuentes, y con ello muchos datos de información, como lo que son artículos, patentes, boletines, etc, de manera automática.

2. "El sistema necesita crear resúmenes automáticos de las fuentes recopilados de manera rápida para cumplir con la entrega de boletines."

Este _concenrs_ explica la necesidad de automatizar los resúmenes de las fuentes obtenidas en un corto periodo de tiempo. Por lo que el sistema debe ser eficiente y rápido en procesar la información de la fuentes.

3. "Los boletines deben ser de fácil acceso en la página web."

Este _concerns_ muestra que los boletines debe ser de fácil acceso en algún parte de la página web, eso indica que sin importar la experiencia del usuario final del sistema, este debe ser capaz de encontrar los boletines publicados.

# Impacto de _Concerns_ en la Arquitectura

Los _concerns_ encontrados previamente tienen un impacto en los atributos de calidad y la arquitectura del sistema, se presentan en el mismo orden anterior:

1. Este _concern_ impacta en la **Escalabilidad**, dado que en un futuro cercano, se espera que el sistema pueda tener la capacidad de ingresar cientos de fuentes de información, y que pueda ser procesadas de manera autónoma sin la necesidad de un usuario controlando el proceso.
Este puede tener efecto en la base de datos elegido, y como los múltiples servicios del sistema acceden a ellos. (NOTA PREGUNTA CRISTOBAL, COMO ESTA DISEÑADO EL ALMACENAMIENTO DE LOS DATOS)

2. Este _concern_ afecta en el **Rendimiento** del sistema, 

3. Este _concern_ es parte la **Usabilidad** del sistema,

# Análisis de Diseño Derivado de los _Concerns_

# Identificación de _Trade-offs_ y Riesgos Asociados
