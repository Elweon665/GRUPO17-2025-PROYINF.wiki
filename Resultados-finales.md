## Aspectos que lograron ser trabajados

Dichos aspectos están relacionadas a las Historias de usuario propuestas previamente, y fueron trabajadas de la siguiente forma:

En lo que respecta a la búsqueda de temas (HU003), se logró implementar un sistema que permite filtrar los boletines por temas, funcionando de forma similar al uso de "tags" en otros sitios web como la misma github por dar un ejemplo, facilitando la búsqueda de los mismos.
También se logró la implementación de la funcionalidad más critica del proyecto en cuestión: La función de solicitar la generación de boletines (HU001), pues, esta funciona como una lista "To Do" que toma la IA basada en GPT-2 y webscrapping, pues, en lo que respecta a la IA, esta se encarga de crear el boletín según los parámetros dados anteriormente, y en base al webscrapping el cual se encarga de buscar en la fuente principal (FIA) algunos temas del boletín en cuestión en base a las noticias de la pagina principal, una vez con las fuentes, se genera el boletín en base a ellas, concretando la solicitud, y si acaso existen más solicitudes, se repite la tarea.

Hablando de los parámetros (HU003), tal como se mencionó anteriormente, al solicitar un boletín es posible definir parámetros sobre el tema del que va a tratar el boletín a generar, de forma que se pueda limitar el contenido del mismo, complementando la funcionalidad anterior.

Se logró implementar el sistema de inicio de sesión, pues, para que un miembro importante de la FIA encargado de las tareas pre-dispuestas relacionadas al ámbito de este proyecto pueda realizar cambios importantes, este se debe identificar como tal, de esta forma, se evita que cualquier persona pueda realizar dichos cambios, protegiendo de cierta forma el contenido de la pagina.

## Asociaciones (Matriz de trazabilidad)