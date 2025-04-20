# Autoevaluación de los Estados Alphas (SEMAT)
* Stakeholders
![imagen](https://github.com/user-attachments/assets/dea6da24-94a6-468b-8963-11abed0e65b9)

* Opportunity
![imagen](https://github.com/user-attachments/assets/ef0bd8ea-310a-4543-8707-2a52e5a1fb76)

* Software System
![imagen](https://github.com/user-attachments/assets/f8d758ce-36eb-461e-b518-355f614ff42f)


* Requirements
![imagen](https://github.com/user-attachments/assets/defb84f2-e370-4470-ac43-3b086f59c6e9)

* Work
![imagen](https://github.com/user-attachments/assets/c3ed267b-ff0d-4aa5-95ec-e2a024ba790d)


* Way of Working
![imagen](https://github.com/user-attachments/assets/558a58fe-4205-4622-8697-3eed68948c60)

* Team
![imagen](https://github.com/user-attachments/assets/421f5a15-69bb-4261-8cdd-1957410be32a)

## Alphas Considerados Prioritarios:
* Requerimientos: Consideramos esta alpha importante, porque como grupo buscamos un objetivo realista. Puesto a que, según lo solicitado en el proyecto, carecemos de conocimientos para crear una IA totalmente funcional. Sin embargo, podemos tomar medidas concretas para implementar algo más sencillo y que se alinee a lo que quiera el cliente. Dado que nuestros conocimientos respecto a la IA son limitados 

* Sistema de software: Podemos tomar la medida de comenzar a definir de forma más concreta la arquitectura de nuestro proyecto, el hardware en donde va a correr junto con las tecnologías de apoyo, además de los riesgos a los que nos podríamos enfrentar.
Puesto a que consideramos que es necesario tener una visión clara de qué sistema se ajusta a los requerimientos actualizados y las capacidades que tiene para así planificar el trabajo de mejor manera, pudiendo así progresar en los otros alphas.

## Identificación de Riesgos
### Alta Exposición:

-IA disfuncional dado nuestros bajos conocimientos
Descripción y objetivo afectado: Nosotros como equipo no tenemos el suficiente conocimiento para implementar la IA solicitada de forma eficiente, y probablemente no dispongamos tampoco del tiempo necesario para implementarlo de forma más avanzada, por lo que afectará al objetivo de implementar una IA que pueda generar artículos por sí mismo.
Impacto: Alto
Probabilidad de ocurrencia: Alto
Medidas de mitigación: Investigar y estudiar más a fondo el funcionamiento de la IA y cómo aplicarlo a lo que el cliente solicita, además de realizar diversas pruebas para estudiar su comportamiento e ir mejorándolo.
Estado del riesgo: Activo y no mitigado.

-IA generando contenido sin sentido
Descripción y objetivo afectado: Como los boletines generados son usados por unidades gubernamentales es necesario que la información sea precisa, pero como se ha visto en las ia de LLM, muchas veces al no poder dar una respuesta satisfactoria procede a generar contenido sin sentido para poder responder al prompt.
Impacto: Alto
Probabilidad de ocurrencia: Alto
Medidas de mitigación: Limitar la “creatividad” de la IA o agregar filtros adicionales a lo que se genere, ya sea en la IA en sí o con personal encargado de hacer visto bueno a lo generado.
Estado de riesgo: No activo

### Mediana exposición:

-Posible descontrol con el sistema de Web Scraping
Descripción y objetivo afectado: El sistema de web scraping permite recopilar la información de diversas fuentes para realizar los informes, sin embargo, detectamos que el sistema podría provocar sobre consultas a algunas páginas si no se regula correctamente (Algo así como un ataque DDoS).
Impacto: Medio
Probabilidad de ocurrencia: Media
Medidas de mitigación: Buscar una forma de limitar la cantidad de consultas a una página externa sin sacrificar la velocidad de búsqueda y filtrado de información, mejorando la eficiencia del sistema.
Estado del riesgo: Activo y no mitigado.

-Forma de trabajo
Descripción y objetivo afectado: La forma de trabajo es por separado, cada miembro se encarga de distintos aspectos de la página, sin embargo, en caso de que alguien tenga cualquier dificultad con poder avanzar en el proyecto los otros no tienen claro cómo ha trabajado esa persona, haciendo más difícil el retomar su trabajo en cuestión, afectando el proyecto de forma general.
Impacto: Alto
Probabilidad de ocurrencia: Bajo
Medidas de mitigación: Comunicarse de forma general con el grupo los avances de cada uno, la forma en la que se realizó, y poder tener las herramientas generales a mano (Si mencionar que se debe aprender a utilizarlos) y sobre todo una documentación general del proyecto, de forma que no sea difícil retomar el trabajo de un compañero que no está presente.
Estado del riesgo: Activo y no mitigado

### Baja exposición:

-Cambios de último minuto solicitado por el cliente:
Descripción y objetivo afectado: El cliente podría solicitar algún cambio profundo con la página en cualquier momento, dependiendo de lo que quiera como fin último del proyecto, por lo que podría cambiar el rumbo del proyecto en mayor o menor medida, sin embargo, debido a la poca comunicación con el mismo, por lo que podría no ocurrir.
Impacto: Medio
Probabilidad de ocurrencia: Baja
Medidas de mitigación: Conversar y comunicarse con el cliente con tal de llegar a un acuerdo de forma que no cambie en mayor medida el proyecto en curso.
Estado del riesgo: No activo
