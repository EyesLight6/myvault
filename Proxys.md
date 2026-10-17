
Los proxys son una herramienta de pentesting muy importante ya que nos permite interceptar peticiones y editarlas a nuestra conveniencia la mayoria de estos trabajan en puertos web como el 80 y 443 entre muchos otros. estos tambien facilitan la repeticion de solicitudes web, cuando ya tenemos configurado un proxy que usaremos estos nos permiten interceptar todas las solicitudes http que haga una aplicacion asi como las respuestas enviadas del backend, por eso mismo se consideran muy esenciales entre los principales usos para estas herramientas estan:

Escaneo de vulnerabilidades de aplicaciones web
Fuzzing web
Crawling web
Mapeo de aplicaciones web
Análisis de solicitudes web
Pruebas de configuración web
Revisiones de código

Algunos de los proxys mas usados estan el burpsuite y el zap la principal diferencia entre estos 2 es que si queremos acceder a todas las funciones del burp tendriamos que usar la version pro/enterprise sin embargo zap fue iniciada por owasp pero la comunidad sigui dandole soporte y agregan herramientas lo que quiere decir que es opencode y gratis, pero llegara un punto en que el que burp tal vez apreciemos el pago por la version ya que nos permitira hacer mejor y eficiente nuestros procesos 

## Interceptar solicitudes

Bien hicimos una pruebas en el que la pagina solo nos dejaba poner numero nada mas pero al interceptarla nos dimos que podiamos cambiar esa solicitud especificamente el valor de ip usando el valor ;ls; en ves de uno para que habia en la pagina (decir que tipo de vulnerabilidad es) hay mas aplicaciones que se pueden dar a estas herramientas como lo son:

Inyecciones SQL (SQL injections)
Inyecciones de comandos (command injections)
Omisión de subida de archivos (upload bypass)
Omisión de autenticación (authentication bypass)
XSS
XXE
Manejo de errores (error handling)
Deserialización (deserialization)

Por eso es esencial saber configurar y usar estas herramientas

## Interceptar respuestas

