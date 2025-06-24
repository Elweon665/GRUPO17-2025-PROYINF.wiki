# Hito 4
- Se ha movido de urls.py de HomePage la url asociada al template de visualización de artículos Articulos.html a la app ArticleInserter
- Se ha movido el template Articulos.html desde HomePage hasta ArticleInserter
- Se ha movido de views.py de HomePage la función ArticuloView a la app ArticleInserter
- Se ha modificado la página 'articles/' quitando de aquí la sección de insertar artículos de forma manual y se ha añadido en cambio un botón con el cual es posible acceder a la nueva url 'articles/insert/' la cual permite utilizar la funcionalidad anterior
- Se ha añadido en urls.py de ArticleInserter la url 'insert/' para manejar la zona en la que se ingresan artículos de forma manual
- Se ha creado el template edit_article.html que posee el contenido de la nueva url 'articles/insert/'

# Hito 5
- Se ha creado la carpeta 'inspections/hito5' que incluye las fotos y resultado de la inspección de código.
- Se ha agregado una carpeta 'loadtest' que incluye las pruebas de cargas y los gráficos resultantes.
- Se ha creado una página en la Wiki sobre las pruebas de cargas.
- Se ha agregado una nueva tabla de escala de Stoy Points en la wiki. [Aquí!](https://github.com/Elweon665/GRUPO17-2025-PROYINF/wiki/Escala-Story-Points)
- Algunas Tag correspondiente a las HU abiertas han cambiado.

### Cambios asociado a corrección de quality
El servicio de Sonarqube identificó dos **quality issues**, ver en [Inspections/Hito 5](https://github.com/Elweon665/GRUPO17-2025-PROYINF/tree/main/Inspections/Hito%205).
- Se ocultó la llave secreta para la ejecución del servidor, solucionando un problema de seguridad. [(Detalle)](https://github.com/Elweon665/GRUPO17-2025-PROYINF/commit/1220e3de0d974259de004dd4b229a93586eb2818)
- Se realizaron arreglos en las funciones del servicio de ArticleInserter, mejorando la mantenibilidad del código. [(Detalle)](https://github.com/Elweon665/GRUPO17-2025-PROYINF/commit/74a3d8be2a979824c1515c03ef1af091db2f946a)
Tiempo Empleado: 50 minutos a 1 hora con 30 minutos.
- Se publicó un versionamiento de las _fixes_ identificados por el inspector de calidad en [Inspections/Hito 5](https://github.com/Elweon665/GRUPO17-2025-PROYINF/tree/main/Inspections/Hito%205).

