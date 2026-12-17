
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

Asi como podemos interceptar solicitudes igual podemos interceptar las respuestas esto nos beneficia de una manera que al hacerlo obtenemos su codigo fuente que ni esto no esta sanitizado podemos modificar y enviar estan cdonsulta nuevamente y lo que hayamos cambiado se reflejera en la aplicaciones web; en el ejemplo que hacemos modificamos el campo donde solo podemos poner numero del 1 - 255 al modificarlo podemos poner texto y tambien definir cuanta longitud tendra esa cadena

## Automatizacion

Tambien podemos automatizar estp ya que burp nos ofrece esta herramienta la cual esta en el menu de proxy: HTTP match and replace rules

En el cual se nos desplegara un cuadro en el que pondremos type, el match (regla) y el replace

Esto nos permite cambiar desde cabeceras de request hasta tambien cambiar valores en las responses que interceptemos, ejemplos de los tipos y su fuincionalidad:

| Tipo                | Dónde busca                     | Ejemplo de uso típico                              |
| ------------------- | ------------------------------- | -------------------------------------------------- |
| Request header      | Headers de la petición          | Inyectar/cambiar un Cookie o header custom         |
| Request body        | Cuerpo completo de la petición  | Modificar cualquier parte del payload enviado      |
| Response header     | Headers de la respuesta         | Quitar headers de seguridad (CSP, X-Frame-Options) |
| Response body       | Cuerpo completo de la respuesta | Habilitar campos deshabilitados, mostrar ocultos   |
| Request param name  | Solo el nombre de un parámetro  | Renombrar un parámetro automáticamente             |
| Request param value | Solo el valor de un parámetro   | Tu caso: inyectar `;ls;` en el valor de `ip`       |
| Request first line  | Método/ruta/versión HTTP        | Redirigir automáticamente a otra ruta              |

Ejemplos de uso:

Inyección de comando en el parámetro `ip`
- **Tipo de Coincidencia:** `Request param value`
- **Coincidencia con Regex:** `True`
- **Cadena de Coincidencia:** `^(\d+)$`
- **Cadena de Reemplazo:** `$1;ls;`
- **Habilitar:** `True`

Cambiar tipo de entrada a texto:  
- `Tipo de Coincidencia`: `Response Body String`.  
- `Coincidencia con Regex`: `False`.  
- `Cadena de Coincidencia`: `type="number"`.  
- `Cadena de Reemplazo`: `type="text"`.  
- `Habilitar`: `True`.  
  
Cambiar longitud máxima a 100:  
- `Tipo de Coincidencia`: `Response Body String`.  
- `Coincidencia con Regex`: `False`.  
- `Cadena de Coincidencia`: `maxlength="3"`.  
- `Cadena de Reemplazo`: `maxlength="100"`.  
- `Habilitar`: `True`.

Asi podemos ir jugando con diferentes cosas de las request y responses


## Repeater 

Esta herramienta que nos afrece burp permite reenviar cualquier solicitud que este en nuestro HTTP History y desde el repetaer modificarla sin necesidad de estar enviando cada una a la vez

En el ejercicio nos piden explorar la solicitud ;ls que hicimos de command injection para buscar otra flag y jugando con el repeater y usando algunos comandos nuevos hacemos busqueda

;grep -rliI "HTB{" /home /root /tmp /var /opt / 2>/dev/null;

lo que hace este command injection es que busca algo relacionado con el texto puesto entre comillas, esto nos arroja 2 archivos .txt y solo es cuestion de leerlos con el comando cat


## Codificacion/Decodificacion

Aveces tendremos que codificar algunas solicitudes para que el servidor web las reconozca al igual que decodificarlas a texto plano cuando nos llegue una response

Codificacion url

Es esencial que las cabeceras esten codificadas en este formato ya que de lo contrario nos podrian mandar algun error el servidor de respuestas, unos caracteres clave son 

- `Espacios`: Pueden indicar el final de los datos de la solicitud si no se codifican
- `&`: De lo contrario, se interpreta como un delimitador de parámetros
- `#`: De lo contrario, se interpreta como un identificador de fragmento

Decodificacion 

Esto nos ayuda a volver algo que es codificado en algo no legible para nosotros, burp ofrece un decoder que nos pueda ayudar pero no con todos solo con algunos 

- HTML
- Unicode
- Base64
- ASCII hex

Codificacion

Esto nos ayuda para dejar una consulta tal cual la hagarramos, supongamos que tenemos un cookie codificada, la volvemos a texto plano le movemos datos para que reconozca como admin y al volver a codificarla y mandar como request tendriamos sesion de admin

## Intruder

Esta es otra herramienta que nos da el burpsuite este es un fuzzers que nos sirve para fuerza bruta, enumeracion y fuzzing web solo tenemos que asignar nuestras posiciones (objetivo) y cargar o agregar los payloads que probaremos y burpsuite lanzara un ataque a estos para comprobar cada payload cargado funcione, tambien podemos hacer un filtro u buscar respuestas de codigo exactas y asi buscar lo que queramos mas facil 
