# Autoevaluación de los Estados Alphas (SEMAT)
* Stakeholders
![imagen](https://github.com/user-attachments/assets/dea6da24-94a6-468b-8963-11abed0e65b9)
Justificación: 
Se observa que se tiene claro que la empresa FIA es el principal interesado del proyecto. Se tiene un acuerdo entre el Stakeholder y nosotros para el desarrollo del proyecto bajo un tiempo dado por este semestre académico. El trato de nuestra forma de trabajo es aceptado por medio de los profesores.
Sin embargo, la poca comunicación con el stakeholder obstaculiza la toma de decisiones que puedan permitirnos desarrollar un software que sea más acorde a las necesidades del cliente. No se tiene una forma de obtener _feedback_ en alguna frecuencia durante el semestre.

* Opportunity
![imagen](https://github.com/user-attachments/assets/ef0bd8ea-310a-4543-8707-2a52e5a1fb76)
Justificación: 
Hasta el momento no hay otro stakeholder interesado en el proyecto, por lo que este apartado se encuentra limitado, se requeriría buscar a otros interesados en tal caso.


* Software System
![imagen](https://github.com/user-attachments/assets/f8d758ce-36eb-461e-b518-355f614ff42f)
Justificación:
No se ha definido bajo qué Hardware se va a ejecutar ni el criterio de arquitectura utilizado, por lo que no podemos decir que la arquitectura haya sido seleccionada. Sin embargo, sí se tiene identificado algunas tecnologías a usar, que son el caso del Framework Django y algunas librerías de Python para web-scraping. Como también se tiene definido cuáles actores accederán al sistema final.


* Requirements
![imagen](https://github.com/user-attachments/assets/defb84f2-e370-4470-ac43-3b086f59c6e9)
Justificación:
Se han identificado a los usuarios y los interesados del proyecto. Se definieron las condiciones de propósitos, como también los requerimientos ordenaos por prioridad.
No podemos decir que el equipo entiende y está de acuerdo con lo que se debería entregar, dado que no sabemos cómo implementar la IA basada en LLM de la forma en la que el cliente lo solicita como tal, por lo que se deberían buscar alternativas.


* Work
![imagen](https://github.com/user-attachments/assets/c3ed267b-ff0d-4aa5-95ec-e2a024ba790d)
Justificación:
No se tiene una información de algún _funding_ por parte del stakeholder, por lo que no se puede considerar cumplido bajo los criterios SEMAT.


* Way of Working
![imagen](https://github.com/user-attachments/assets/558a58fe-4205-4622-8697-3eed68948c60)
Justificación:
Dado a la poca comunicación con el cliente, no se puede confirmar que el mismo esté de acuerdo con los principios del equipo, no tampoco la aprobación de las herramientas, y hasta el momento no se ha encontrado una forma de comunicarse de forma más activa con el cliente para poder cumplir con dichos puntos. Si el equipo ha aceptado los principios como también se combrende cual es el contexto operacional del proyecto.


* Team
![imagen](https://github.com/user-attachments/assets/421f5a15-69bb-4261-8cdd-1957410be32a)
Justificación:
Bajo el criterio SEMAT, si se ha definido cuál es la misión y compromiso de equipo. También se definieron que no puede haber mecanismo de crecimiento, dado por las restricciones definidas por el curso. Pero se carece de reglas de gobernanza y de un modelo de liderazgo definido. Por lo que faltaría definir un modelo y un líder del equipo para lograr avanzar en los requerimientos de equipo.


## Alphas Considerados Prioritarios:
* Requerimientos: Consideramos esta Alpha importante, porque como grupo buscamos un objetivo realista. Puesto a que, según lo solicitado en el proyecto, carecemos de conocimientos para crear una IA totalmente funcional. Sin embargo, podemos tomar medidas concretas para implementar algo más sencillo y que se alinee a lo que quiera el cliente. Dado que nuestros conocimientos respecto a la IA son limitados 

* Sistema de software: Podemos tomar la medida de comenzar a definir de forma más concreta la arquitectura de nuestro proyecto, el hardware en donde va a correr junto con las tecnologías de apoyo, además de los riesgos a los que nos podríamos enfrentar.
Puesto a que consideramos que es necesario tener una visión clara de qué sistema se ajusta a los requerimientos actualizados y las capacidades que tiene para así planificar el trabajo de mejor manera, pudiendo así progresar en los otros Alphas.


***

## Identificación de Riesgos
### Alta Exposición:

#### 1A. IA disfuncional dado nuestros bajos conocimientos

Descripción y objetivo afectado: Nosotros como equipo no tenemos el suficiente conocimiento para implementar la IA solicitada de forma eficiente, y probablemente no dispongamos tampoco del tiempo necesario para implementarlo de forma más avanzada, por lo que afectará al objetivo de implementar una IA que pueda generar artículos por sí mismo.

> Impacto: Muy Alto

> Probabilidad de ocurrencia: Alto

> Medidas de mitigación: Investigar y estudiar más a fondo el funcionamiento de la IA y cómo aplicarlo a lo que el cliente solicita, además de realizar diversas pruebas para estudiar su comportamiento e ir mejorándolo.

> Estado del riesgo: Activo y no mitigado.

#### 2A. IA generando contenido sin sentido
Descripción y objetivo afectado: Como los boletines generados son usados por unidades gubernamentales, es necesario que la información sea precisa, pero como se ha visto en las IA de LLM, muchas veces al no poder dar una respuesta satisfactoria genera contenido sin sentido para poder responder al prompt.
> Impacto: Alto

> Probabilidad de ocurrencia: Alto

> Medidas de mitigación: Limitar la “creatividad” de la IA o agregar filtros adicionales a lo que se genere, ya sea en la IA en sí o con personal encargado de hacer visto bueno a lo generado.

> Estado de riesgo: No activo

### Mediana exposición:

#### 1M. Posible descontrol con el sistema de Web Scraping
Descripción y objetivo afectado: El sistema de web scraping permite recopilar la información de diversas fuentes para realizar los informes, sin embargo, detectamos que el sistema podría provocar sobre consultas a algunas páginas si no se regula correctamente (Algo así como un ataque DDoS).
> Impacto: Medio

> Probabilidad de ocurrencia: Media

> Medidas de mitigación: Buscar una forma de limitar la cantidad de consultas a una página externa sin sacrificar la velocidad de búsqueda y filtrado de información, mejorando la eficiencia del sistema.

> Estado del riesgo: Activo y no mitigado.

#### 2M. Forma de trabajo
Descripción y objetivo afectado: La forma de trabajo es por separado, cada miembro se encarga de distintos aspectos de la página, sin embargo, en caso de que alguien tenga cualquier dificultad con poder avanzar en el proyecto los otros no tienen claro cómo ha trabajado esa persona, haciendo más difícil el retomar su trabajo en cuestión, afectando el proyecto de forma general.
> Impacto: Alto

> Probabilidad de ocurrencia: Bajo

> Medidas de mitigación: Cada miembro deberían de comunicarce de manera abierta con el grupo los avances realizados. Informando la forma y herramientas utilizadas del trabajo. Registrando en una documentación del proyecto la forma de útilizar dicha herramienta. Logrando de que otro miembro del equipo pueda retomar de manera eficiente el trabajo.

> Estado del riesgo: Activo y no mitigado

### Baja exposición:

#### 1B. Cambios de último minuto solicitado por el cliente:
Descripción y objetivo afectado: El cliente podría solicitar algún cambio profundo con la página en cualquier momento, dependiendo de lo que quiera como fin último del proyecto, por lo que podría cambiar el rumbo del proyecto en mayor o menor medida, sin embargo, debido a la poca comunicación con el mismo, por lo que podría no ocurrir.
> Impacto: Medio

> Probabilidad de ocurrencia: Baja

> Medidas de mitigación: Conversar y comunicarse con el cliente con tal de llegar a un acuerdo de forma que no cambie en mayor medida el proyecto en curso.

> Estado del riesgo: No activo

## Priorización de Riesgos
Los riesgos están priorizados de mayor riesgo a menor riesgo medido. Siendo una clasificación algún factor del impacto por la probabilidad de ocurrencia.
1. 1A, IA Disfuncional.
2. 2A, Generación sin Sentido por IA.
3. 1M, Descontrol con el sistema de Web Scraping.
4. 2M, Formas de Trabajo.
4. 1B, Cambios de último minutos por el cliente.