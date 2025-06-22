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
