Para este proyecto hemos decidido utilizar la API para la base de datos del proyecto Sqlite3 con la capa REST, con la siguiente información:
(Cabe recalcar que muchas de las interacciones (No todas) se realizan mayormente por los códigos HTML creados)

<h2>Entradas y salidas</h2>
Las entradas de la API van a estar dadas por lo siguiente:

-Solicitudes de creación de boletines.
-Parámetros dados para la creación de los boletines
-Interacción con la IA para almacenar los boletines generados por la misma.
-Fuentes de información para la creación de los boletines

Mientras que las salidas van a ser:

-Entrega de los boletines solicitados.
-Entregar las fuentes de información del boletín en cuestión
(Los boletines solicitados van a ser devueltos en formato pdf)

<h2>URI</h2>

La URI para poder interactuar con la API va a estar dado por:

Consultar Webscrap:

/scrap/

/scrap/news?page=<page_name>

/scrap/?page=<page_name>

Manejar usuarios/autenticacion:

/login/

/register/

/logout/

Generar boletin:

/tags/

<h2>Verbos a usar</h2>
Consultar Webscrap:

GET

GET

GET


Manejar Usuarios:

POST

POST

POST/DELETE


Generar boletin:

POST


<h2>Códigos de respuesta</h2>
Listar recursos:
- 200 OK — Recurso encontrado.

Obtener recursos específicos:
- 200 OK — Recurso encontrado.
- 404 Not Found — Recurso no encontrado.

Crear recurso:
- 201 Created — Recurso creado.
- 400 Bad Request — Datos no válidos.

Actualizar recurso:
- 200 OK — Recurso actualizado.
- 404 Not Found — Recurso no encontrado.

Eliminar un recurso:
- 204 No Content — Recurso eliminado.
- 404 Not Found — Recurso no encontrado.
