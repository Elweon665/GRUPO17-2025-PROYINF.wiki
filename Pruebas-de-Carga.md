# Metodología
Se diseñaron tres pruebas de carga usando Apache JMeter 5.6.3. Cada prueba se realizaron de manera cliente-servidor local, usando el siguiente Hardware:
* CPU: AMD Ryzen 5700G 4.650MHz 8c/16t
* RAM: 2x8GB DDR4 3600 MT/s
* GPU: AMD Radeon RX7900 GRE 16BG
* Memoria: SSD NVMe 1TB
* Funete de Poder: 850W
* OS: Windows 11 Pro 24H2
Las tres pruebas realizadas son:
1. 1000 Threads con un periodo de aceleración de 60 segundos, cada usuario hace 7 HTTP request GET a los 7 menús (Home, Boletín, Manejar Webscrap, Generar resumen, Administrar, Iniciar sesión, registrarse) 10 veces por ciclo.
2. 10 Threads con un periodo de aceleración de 120 segundos, cada usuario hace dos peticiones HTTP, la primera es GET generar resumen, y el segundo realiza un POST, enviando un texto a resumir.
3. 2500 Threads con un periodo de aceleración de 10 segundos, cada usuario hace tres peticiones HTTP, la primera es GET Administrar artículo, seguido por un GET para editar el artículo, finalmente hace un POST para editar el resumen asociado.

Las tres pruebas de cargas fueron creadas para medir el tiempo de respuesta de múltiples usuarios realizando peticiones HTTP simultáneamente.

# Resultados

### Prueba 1
![](https://github.com/Elweon665/GRUPO17-2025-PROYINF/blob/main/loadtest/Response%20Times/Response%20Time%20Test%201.png)

### Prueba 2
![](https://github.com/Elweon665/GRUPO17-2025-PROYINF/blob/main/loadtest/Response%20Times/Response%20Time%20Test%202.png)

### Prueba 3
![](https://github.com/Elweon665/GRUPO17-2025-PROYINF/blob/main/loadtest/Response%20Times/Response%20Time%20Test%203.png)

_Las imágenes están guardadas en la carpeta loadtest/Response Times/ para mejor resolución._

# Análisis de Resultados
Se puede ver que el tiempo de respuesta de las peticiones en la primera prueba se mantiene en una media debajo de los 2 segundos, indicando que el servidor puede dar una carga a varios usuarios en pequeña escala. Sin embargo no es el caso para la segunda prueba, donde el tiempo de respuesta se dispara a varios minutos en las peticiones POST. Para la tercera prueba, podemos ver una estabilidad en el tiempo de respuesta hasta casi al final de la prueba, donde el tiempo de respuesta aumenta repentinamente y disminuye lentamente.
De esto podemos pensar en algunas razones lógicas del porque los tiempos altos de respuestas:
1. Para la segunda prueba, generar un resumen implica el uso de un LLM que está instalado de manera local en el servidor. Este algoritmo usa recursos de CPU, siendo este poco optimizado para un uso masivo simultáneo.
2. En la tercera prueba, este incluye una escritura en la base de datos del servidor, dado que al comienzo son varios hilos, las peticiones por usuarios de van alternando, por lo que las request POST se ejecutan con poca latencia. Hasta al final, donde se realizan varias peticiones POST simultáneamente, provocando un aumento de latencia, dado que las BD tiene que hacer escrituras secuencialmente.
3. En generar, los recursos como RAM y tiempo de CPU se hicieron escasos durante las pruebas, generando muchas escrituras sobre paginadas y reduciendo el rendimiento del sistema, y con ello los recursos del servidor.

# Conclusión
Gracias al análisis, se puede ver un camino de mejoras y recomendaciones futuras:
* Optimizar el algoritmo de LLM para que permita el uso de GPU o comprar las licencias de uso en nube de otra compañía para separar el servidor y el LLM.
* Cambiar o mejorar el sistema de bases de datos para permitir almacenar las peticiones POST y con ello no congelar la navegación del usuario frente a una alta demanda.
* Ejecutar el servicio en un sistema operativo especializado para mejor rendimiento y asignación de recursos de Hardware.