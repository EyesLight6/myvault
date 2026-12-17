Esta es una tecnica esencial que hay que aprender principalmente porque nos ayuda a identifcar anomalias o vulnerabilidades que con tecnicas comunes no detectamos, esta tambien ayuda a automatizar estas pruebas asi los analistas se centrarian mas en los resultado que en hacerlos, esto es eficiente y menos cansado 

## Fuzzing vs.  Fuerza bruta

- El fuzzing basicamente se basa en mandar payloads a las paginas o destinos objetivos para ver como reaccionan, podriamos mandar desde cadenas de texto poco coherentes, , mutaciones de parametros o caracteres aleatorios cada uno de estos nos mostrara diferentes reacciones a la pagina como ya se mecionono, de aqui podrian salir varias vulnerabilidades
- La fuerza bruta en esencia es ir con una wordlist ya hecha y probar cada palabra de esta misma con el el sitio objetivo de tal manera que tengamos acceso, se suele depender de una wordlist y este procesos podria ser tardado ya que se hace prueba y error de cada palabra

## ¿Por que hacer fuzzing?

- Nos permite ver vulnearbilidades ocultas, al mandarle diferentes cadenas extrañas la pagina puede reaccionar de forma que se revele algo en codigo de la aplicacion
- Automatizan las pruebas, al usar herramientas fuzzing con solo poner el payload y dirigirlo hace que sea mas facil y podamos hacer esto con varios objetivos asi no nos centramos en hacerlo uno por uno
- Permiten ponerlos en escenarios realistas ya que los fuzzers nos pueden ayudar a imitar ataques que suelen pasar ya estando en produccion, esto nos ayuda a saber como reaccionar y preveerlos
- Nos ayuda a mejorar el trabajo de codigo ya que si esta practica la empleamos durante todo el desarrollo del software nos hace darnos cuenta de posibles vulnerabilidades antes de entragar algo al publico que pueda ser poco seguro 

## Fuzzing de directorios y archivos

Las aplicaciones web normalmente ocultan archivos o carpetas que para el usuario comun no son visibles por lo que no se considera mantenrrlos seguros pero si llegase a pasar que un fuzzers hace de las suyas en una aplicacion web podrian quedar expuestos archivos con credenciales, claves API e incluso codigos fuentes por ello para un pentester es de suma importancia encontrar para que al momento de hacer un analisis a una aplicaciones web podria encontrar software no actualizado entre otras cosas que hace que carezcan de robustes, esta practica es la mas eficiente para encontrar archivos ocultos o carpetas

#### Within the "webfuzzing_hidden_path" path on the target system (ie http://IP:PORT/webfuzzing_hidden_path/), fuzz for folders and then files to find the flag.

Primero haces fuzz para ver si hay algun documento o carpeta, especificando la ruta de nuestra wordlist y nuestra url:

```
ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://154.57.164.67:30462/webfuzzing_hidden_path/FUZZ -e .php,.html,.txt,.bak,.js -v
```

Salida:
```
| URL | http://154.57.164.67:30462/webfuzzing_hidden_path/flag
```

Viendo esto tenemos una carpeta llamada flag, ahora hagamosle fuzzing a esta carpeta para ver que hay dentro de ella:

```
ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://154.57.164.67:30462/webfuzzing_hidden_path/flag/FUZZ -e .php,.html,.txt,.bak,.js -v 
```

Viendo esto obtenemos lo siguiente:

```
| URL | http://154.57.164.67:30462/webfuzzing_hidden_path/flag/flag.html
```

## Fuzzing recursivo

Esta es una tecnica para automatizar el fuzzing a una aplicacion web, funciona de la siguiente manera: 

- Nos dan una pagina principal a la que le hagamos fuzzing, si utilizamos esta tecnica descubriremos 1 o mas directorios es decir
	- Encontramos haciendo el primer fuzzing https://page/lv1/
- Lo que hace ahora es dejar de lado esta ruta para que al terminar la carpeta inicial o principal continue con esa otra ruta

Puede ser asi infinitamente hasta darnos algo que comprometa la seguridad de la pagina web, algunos de sus parametros serian los siguientes:

-recursion-depth : Esta establece hasta que profundidad llegara el fuzzing es decir si llega hasta el nivel 2 de la carpeta principal

-rate : Con esta controlas la tasa en el que ffuf envia peticiones por segundo

-timeout : Este es un tiempo de espera para las peticiones individuales, ayuda a que el fuzzer no se quede en objetivos que no dan una respuesta

Asi con esto mismo nos evita quiza horas de trabajo al hacer fuzz a cada directorio que nos vamos encontrando, solo hay tener cuidado con los parametros ya mencionados para que el servidor de la aplicacion web falle o se trabe 

## Fuzzing de parametros

Para empezar ya hablamos de como hacer fuzzing para encontrar archivos o directorios pero ahora hacer fuzzing a parametros es un poco diferente ya que estos llevan informacion de aplicacion web a la base de datos cada uno sirve para diferentes cosas

### Parametro GET

Este parametro normalmente lo podemos ver una una url ya que este basicamente es una consulta para buscar o filtrar no afectan en nada al servidor van despues de un signo de interrogacion (?) y hay multiples parametros se unen o encadenan usando un ampersand (&)

#### Ejemplo
```
https://example.com/search?query=fuzzing&category=security
```

En esta URL:

- `query` es un parámetro con el valor "fuzzing"
- `category` es otro parámetro con el valor "security"

### Parametro POST

El parametro post ya no es visible en una url como tal ya que este lleva informacion sensible o privada dentro de la solicitud HTTP

Basicamente esto pasa cuando inicias sesion en algun lugar o pones informacion privada:

1. Se recopila la informacion en los campos necesarios
2. Se codifican en un formato que casi siempre suelen ser: 
	- `application/x-www-form-urlencoded`: Este formato codifica los datos como pares clave-valor separados por ampersands (`&`), de forma similar a los parámetros GET pero ubicados dentro del cuerpo de la solicitud en lugar de la URL.
	- `multipart/form-data`: Este formato se utiliza al enviar archivos junto con otros datos. Divide el cuerpo de la solicitud en múltiples partes, cada una conteniendo una pieza específica de datos o un archivo.
3. Esto se pone dentro de una solicitud HTTP POSTy se envian al servidor web
4. El servidor recibe, decodifica y procesa los datos segun la aplicacion

Saber esto es importante ya que son como puertas de enlace en las cuales interactuamos con la aplicacion web, si manipularamos sus caracteres podrias ver diferentes comportamientos de la aplicacion y quien sabe y mostrarnos algo que no se deberia


## Ejercicios

#### What flag do you find when successfully fuzzing the GET parameter?

Primero hagamos un curl a la pagina objetivo con una solicitud get

```
curl http://IP:PORT/get.php
```

Y lo que nos devuelve es lo siguiente

```
Invalid parameter value x:
```

Esto nos quiere decir que falta el parametro "x" en la consulta, asi que usando wenum podemos hacer lo siguiente

```
wenum -w /usr/share/seclists/Discovery/Web-Content/common.txt --hc 404 -u "http://IP:PORT/get.php?x=FUZZ"
```

Definimos con -w la wordlist que usaremos, ocultamos los codigos de respuesta que sean 404 con el parametro --hc ya que no nos interesan esos, y en la url ponemos el parametro x al final con FUZZ sabiendo que la herramienta ahi tendria que hacer fuzzing

Esto nos devolvera una url valida para consultar

#### What flag do you find when successfully fuzzing the POST parameter?

Para esto haremos una consulta post por medio de curl con el parametro -d esta ira vacia

```
curl -d "" http://IP:PORT/post.php
```

Lo que nos devuelve es lo siguiente:

```
Invalid parameter value 
y:
```

Esto no hace saber que falta el parametro "y" dentro de nuestra consulta sabiendo esto podemos hacer fuzzing

```
fuf -u http://IP:PORT/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -mc 200 -v
```

Usando ffuf definimos nuestra la url con -u, nuestro metodo con -X la cabecera o tipo de codificacion con -H, lo que hace que la consulta sea POST -d junto con nuestro parametro y la palabra FUZZ para que la herramienta haga fuzzing a eso, destacamos los codigos de respuesta 200 y que nos de la url con -v

Nos arroja un resultado

```
Status: 200, Size: 26, Words: 1, Lines: 2, Duration: 204ms]
| URL | http://154.57.164.68:37646/post.php
    * FUZZ: ******
```

Ahora haremos un curl ya con el parametro y su valor hayado

```
curl -d "y=SU..." http://IP:PORT/post.php
```


## Fuzzing de Hosts Virtuales y Subdominios

Tambien podemos hacer fuzzing a host virtuales y subdominios principalmente para encontrar ya sea los mismo vhost o subdominios pero que estan ocultos o olvidados y quiza tener alguna vulnerabilidad dentro

| Característica       | Hosts Virtuales                                                                  | Subdominios                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Identificación       | Identificados por la cabecera `Host` en las solicitudes HTTP.                    | Identificados por registros DNS, que apuntan a direcciones IP específicas.                                                                |
| Propósito            | Utilizados principalmente para alojar múltiples sitios web en un único servidor. | Utilizados para organizar diferentes secciones o servicios dentro de un sitio web.                                                        |
| Riesgos de Seguridad | Vhosts mal configurados pueden exponer aplicaciones internas o datos sensibles.  | Pueden ocurrir vulnerabilidades de toma de control de subdominios (subdomain takeover) si los registros DNS se gestionan incorrectamente. |

Para esto podemos usar gobuster junto con una lista de palabras y con sus reglas para especificar si hacemos fuzzing a subdominios o vhost

## Ejercicios

#### ### Using GoBuster against the target system to fuzz for vhosts using the common.txt wordlist, which vhost starts with the prefix "web-"? Respond with the full vhost, eg web-123.inlanefreight.htb.

Para este ejercicio usamos el siguiente comando junto con una wordlist de la siguiente manera:

```
gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/Web-Content/common.txt --append-domain
```

`gobuster vhost` : Aqui definimos que usaremos el gobuster para hacer el fuzzing a un vhost 
`-u` : Con este especificamos la url
`-w` : Este parametro señala la url que vamos a usar
`--append-domain` : Esta hace indica a gobuster que ponga al final la palabra al final del dominio asi formar una direccion de dominio correcto

Esto nos mostrara varios resultados pero nos centramos los que tengan el codigo de respuesta 200, pero nos centramos en este:

`web-beans.inlanefreight.htb:39742 Status: 200 [Size: 108]`

#### Using GoBuster against inlanefreight.com to fuzz for subdomains using the subdomains-top1million-5000.txt wordlist, which subdomain starts with the prefix "su"? Respond with the full vhost, eg web.inlanefreight.com.

Para este ejercicio usaremos casi las mismas reglas:

```
gobuster dns -d inlanefreight.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

`gobuster dns` : Este activa el modo fuzzing de dns que es para buscar subdominios

`--do` : Esta regla define el dominio al que le haremos fuzzing

Al ejecutar optenemos en primeras impresiones salen demasiados pero basta con revisar los primeros para descubrir cual es el que nos solicitan:

`support.inlanefreight.com`

## Filtrado de salidas fuzzing

Las herramientas fuzzing al utilizarlas nos ofrecen una amplia variedad de respuestas y buscar una en especifico podria ser un poco desgastante por ello las misma herramientas ofrecen una forma de filtrar la salida al usarlos

##### Gobuster

Los comando para filtrar respuesta en esta herramienta son los siguientes:

|Flag|Descripción|Ejemplo de Escenario|
|---|---|---|
|`-s` (include)|Incluir solo respuestas con los códigos de estado especificados (separados por comas).|Estás buscando redirecciones, por lo que filtras por los códigos `301,302,307`.|
|`-b` (exclude)|Excluir respuestas con los códigos de estado especificados (separados por comas).|El servidor devuelve muchos errores 404. Exclúyelos con `-b 404`.|
|`--exclude-length`|Excluir respuestas con longitudes de contenido específicas (separadas por comas, admite rangos).|No te interesan las respuestas de 0 o 404 bytes, así que usa `--exclude-length 0,404`.|

Ejemplo:

`gobuster dir -u http://example.com/ -w wordlist.txt -s 200,301 --exclude-length 0`

Aqui buscamos codigos de respuesta 200 y 301, excluimos las respuestas con valor 0

##### FFUF 

|lag|Descripción|Ejemplo de Escenario|
|---|---|---|
|`-mc` (match code)|Incluir solo las respuestas que coincidan con los códigos de estado especificados. Puedes proporcionar un único código, múltiples códigos separados por comas o rangos de códigos separados por guiones (p. ej., `200,204,301`, `400-499`). El comportamiento por defecto es coincidir con los códigos 200-299, 301, 302, 307, 401, 403, 405 y 500.|Después del fuzzing, notas muchas redirecciones 302 (Found), pero estás principalmente interesado en respuestas 200 (OK). Usa `-mc 200` para aislarlas.|
|`-fc` (filter code)|Excluir las respuestas que coincidan con los códigos de estado especificados, usando el mismo formato que `-mc`. Esto es útil para eliminar códigos de error comunes como 404 Not Found.|Un análisis devuelve muchos errores 404. Usa `-fc 404` para eliminarlos de la salida.|
|`-fs` (filter size)|Excluir respuestas con un tamaño o rango de tamaños específico. Puedes especificar tamaños únicos o rangos usando guiones (p. ej., `-fs 0` para respuestas vacías, `-fs 100-200` para respuestas de entre 100 y 200 bytes).|Sospechas que las respuestas interesantes serán mayores de 1KB. Usa `-fs 0-1023` para filtrar las respuestas más pequeñas.|
|`-ms` (match size)|Incluir solo las respuestas que coincidan con un tamaño o rango de tamaños específico, usando el mismo formato que `-fs`.|Estás buscando un archivo de respaldo que sabes que tiene un tamaño exacto de 3456 bytes. Usa `-ms 3456` para encontrarlo.|
|`-fw` (filter out number of words in response)|Excluir respuestas que contengan el número especificado de palabras en la respuesta.|Estás filtrando un número específico de palabras de las respuestas. Usa `-fw 219` para filtrar las respuestas que contengan esa cantidad de palabras.|
|`-mw` (match word count)|Incluir solo respuestas que tengan la cantidad especificada de palabras en el cuerpo de la respuesta.|Estás buscando mensajes de error cortos y específicos. Usa `-mw 5-10` para filtrar respuestas con entre 5 y 10 palabras.|
|`-fl` (filter line)|Excluir respuestas con un número o rango de líneas específico. Por ejemplo, `-fl 5` filtrará las respuestas con 5 líneas.|Notas un patrón de mensajes de error de 10 líneas. Usa `-fl 10` para filtrarlos.|
|`-ml` (match line count)|Incluir solo respuestas que tengan la cantidad especificada de líneas en el cuerpo de la respuesta.|Estás buscando respuestas con un formato específico, como 20 líneas. Usa `-ml 20` para aislarlas.|
|`-mt` (match time)|Incluir solo las respuestas que cumplan una condición específica de tiempo hasta el primer byte (TTFB). Esto es útil para identificar respuestas que son inusualmente lentas o rápidas, lo que podría indicar un comportamiento interesante.|La aplicación responde lentamente al procesar ciertas entradas. Usa `-mt >500` para encontrar respuestas con un TTFB superior a 500 milisegundos.|

Ejemplos de uso:

`Encuentra directorios con código de estado 200, basándose en la cantidad de palabras, y un tamaño de respuesta mayor a 500 bytes ffuf -u http://example.com/FUZZ -w wordlist.txt -mc 200 -fw 427 -ms >500

`Filtra las respuestas con códigos de estado 404, 401 y 302  ffuf -u http://example.com/FUZZ -w wordlist.txt -fc 404,401,302`
`
`Encuentra archivos de respaldo con la extensión .bak y un tamaño entre 10KB y 100KB                                     ffuf -u http://example.com/FUZZ.bak -w wordlist.txt -fs 0-10239 -ms 10240-102400`

##### Wenum

|Flag|Descripción|Ejemplo de Escenario|
|---|---|---|
|`--hc` (hide code)|Excluir respuestas que coincidan con los códigos de estado especificados.|Después del fuzzing, el servidor devolvió muchos errores 400 Bad Request. Usa `--hc 400` para ocultarlos y centrarte en otras respuestas.|
|`--sc` (show code)|Incluir solo respuestas que coincidan con los códigos de estado especificados.|Solo te interesan las solicitudes exitosas (200 OK). Usa `--sc 200` para filtrar los resultados en consecuencia.|
|`--hl` (hide length)|Excluir respuestas con la longitud de contenido especificada (en líneas).|El servidor devuelve mensajes de error detallados con muchas líneas. Usa `--hl` con un valor alto para ocultarlos y centrarte en respuestas más cortas.|
|`--sl` (show length)|Incluir solo respuestas con la longitud de contenido especificada (en líneas).|Sospechas que una respuesta específica con un recuento de líneas conocido está relacionada con una vulnerabilidad. Usa `--sl` para localizarla.|
|`--hw` (hide word)|Excluir respuestas con el número de palabras especificado.|El servidor incluye frases comunes en muchas respuestas. Usa `--hw` para filtrar las respuestas con esos recuentos de palabras.|
|`--sw` (show word)|Incluir solo respuestas con el número de palabras especificado.|Estás buscando mensajes de error cortos. Usa `--sw` con un valor bajo para encontrarlos.|
|`--hs` (hide size)|Excluir respuestas con el tamaño de respuesta especificado (en bytes o caracteres).|El servidor envía archivos grandes para solicitudes válidas. Usa `--hs` para filtrar estas respuestas grandes y centrarte en las más pequeñas.|
|`--ss` (show size)|Incluir solo respuestas con el tamaño de respuesta especificado (en bytes o caracteres).|Estás buscando un tamaño de archivo específico. Usa `--ss` para encontrarlo.|
|`--hr` (hide regex)|Excluir respuestas cuyo cuerpo coincida con la expresión regular especificada.|Filtra las respuestas que contengan el mensaje «Internal Server Error». Usa `--hr "Internal Server Error"`.|
|`--sr` (show regex)|Incluir solo respuestas cuyo cuerpo coincida con la expresión regular especificada.|Filtra por respuestas que contengan la cadena «admin» usando `--sr "admin"`.|
|`--filter`/`--hard-filter`|Filtro de propósito general para mostrar/ocultar respuestas o evitar su postprocesamiento usando una expresión regular.|`"--filter "Login"` mostrará solo las respuestas que contengan «Login», mientras que `"--hard-filter "Login"` las ocultará y evitará que cualquier plugin las procese.|

`Mostrar solo solicitudes exitosas y redirecciones:              wenum -w wordlist.txt --sc 200,301,302 -u https://example.com/FUZZ`

##### Feroxbuster

| Flag                    | Descripción                                                                                                                              | Ejemplo de Escenario                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `--dont-scan` (Request) | Excluir URLs o patrones específicos del análisis (incluso si se encuentran en enlaces durante la recursión).                             | Sabes que el directorio `/uploads` solo contiene imágenes, así que puedes excluirlo usando `--dont-scan /uploads`.          |
| `-S`, `--filter-size`   | Excluir respuestas según su tamaño (en bytes). Puedes especificar tamaños únicos o rangos separados por comas.                           | Has notado muchas páginas de error de 1KB. Usa `-S 1024` para excluirlas.                                                   |
| `-X`, `--filter-regex`  | Excluir respuestas cuyo cuerpo o cabeceras coincidan con la expresión regular especificada.                                              | Filtra las páginas con un mensaje de error específico usando `-X "Access Denied"`.                                          |
| `-W`, `--filter-words`  | Excluir respuestas con un recuento de palabras o un rango de recuentos de palabras específico.                                           | Elimina respuestas con muy pocas palabras (p. ej., mensajes de error) usando `-W 0-10`.                                     |
| `-N`, `--filter-lines`  | Excluir respuestas con un recuento de líneas o un rango de recuentos de líneas específico.                                               | Filtra páginas largas y detalladas con `-N 50-`.                                                                            |
| `-C`, `--filter-status` | Excluir respuestas basadas en códigos de estado HTTP específicos. Esto opera como una lista de denegación (denylist).                    | Suprime códigos de error comunes como 404 y 500 usando `-C 404,500`.                                                        |
| `--filter-similar-to`   | Excluir respuestas que sean similares a una página web dada.                                                                             | Elimina páginas duplicadas o casi duplicadas basándote en una página de referencia usando `--filter-similar-to error.html`. |
| `-s`, `--status-codes`  | Incluir solo respuestas con los códigos de estado especificados. Esto opera como una lista de admisión (allowlist) (por defecto: todos). | Céntrate en las respuestas exitosas usando `-s 200,204,301,302`.                                                            |

`Encuentra directorios con código de estado 200, excluyendo respuestas de más de 10KB o que contengan la palabra "error" feroxbuster --url http://example.com -w wordlist.txt -s 200 -S 10240 -X "error"`


#### What flag do you find when successfully fuzzing the POST parameter?

Empleamos ffuf o el que nos parezca conveniente para esto y usamos los parametros aprendidos

```
ffuf -u http://IP:PORT/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -v -mc 200
```

Para esto buscamos un codigo de respuesta 200 para saber que la pagina existe ya que los demas codigos de respuesta no nos servirian

Ahora una vez encontrado el valor de y, como es un metodo post no podemos acceder a el desde nuestro navegador por ello hacemos un curl asignandole el valor que ya conocemos a y 

```
curl -d "y=SUNWmc" http://IP:PORT/post.php
```

Y esto nos devolvera una flag

## Validar hallazgos

A menudo al hacer fuzzing nos pueden dar resultados falsos positivos o positivos falsos, que quiere decir esto que aveces pueden activarse las alertas de la herramienta de fuzzing diciendo que encontro algo que en realidad no existe o viceversa, por ella tenemos que verificarlo para asegurarnos de que no se equivoque la herramienta para ello usamos curl dirigido al objetivo una respuesta en la cabecera Content-Length de valor 0 podria no contener nada pero si es mayor que 0 probablemente haya algo ahi dentro

#### Fuzz the target system using DirBuster-2007_directory-list-2.3-medium.txt, looking for a hidden directory. Once you have found the hidden directory, responsibly determine the validity of the vulnerability by analyzing the tar.gz file in the directory. Answer using the full Content-Length header, eg "Content-Length: 1337"


Primero hacemos fuzzing como nos indican buscando algo que termine en .gz, usamos feroxbuster de la siguiente manera:

```
feroxbuster -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -u http://154.57.164.64:38546/ -x .php,.gz -t 300 
```

Esto nos arroja una respuesta unica con un tar.gz asi que hacemos curl a la url que nos proporcionaron

```
curl -I http://154.57.164.64:38546/ur-hiddenmember/backup.tar.gz
```

Verificamos todas las cabeceras y sabemos que este es una direccion valida

## API WEB

### Qué es una Web API?

Una **API Web** (Interfaz de Programación de Aplicaciones Web) es un conjunto de reglas que permite que diferentes aplicaciones de software se comuniquen entre sí a través de la web. Funciona como un puente entre un servidor, que tiene los datos y la funcionalidad, y un cliente (como un navegador o una app móvil) que necesita acceder a ellos.

### Tipos de APIs

- **REST (Representational State Transfer)**: Es el estilo más popular. Utiliza métodos HTTP estándar (`GET`, `POST`, `PUT`, `DELETE`) para realizar operaciones en recursos identificados por URLs únicas. Generalmente, intercambia datos en formatos ligeros como JSON o XML.
- **SOAP (Simple Object Access Protocol)**: Es un protocolo más formal y estricto que utiliza XML para definir los mensajes. A menudo incluye funciones integradas de seguridad y fiabilidad, por lo que es común en aplicaciones empresariales que requieren alta integridad de los datos.
- **GraphQL**: Es un lenguaje de consulta para APIs más moderno. A diferencia de REST, que tiene múltiples endpoints, GraphQL usa un único endpoint. Esto permite al cliente solicitar exactamente los datos que necesita en una sola petición, evitando recibir datos de más o de menos.

### Ventajas de las Web APIs

Las APIs son fundamentales en el desarrollo moderno porque:

- **Promueven la reutilización de código** y facilitan la creación de aplicaciones complejas.
- **Permiten integrar servicios de terceros** fácilmente (por ejemplo, inicios de sesión con redes sociales o procesamiento de pagos).
- **Son la base de la arquitectura de microservicios**, que divide grandes aplicaciones en servicios más pequeños e independientes, mejorando la escalabilidad y la flexibilidad.

### Diferencia entre una API y un Servidor Web

Aunque ambos son importantes, tienen propósitos distintos:

- Un **servidor web** está diseñado principalmente para entregar contenido y páginas web (HTML, CSS, imágenes) a un navegador para que un usuario las vea.
- Una **API** está diseñada para que las aplicaciones se comuniquen entre sí, intercambiando datos (en formatos como JSON o XML) y ejecutando acciones sin una interacción directa del usuario.

Entender estas diferencias es clave para el fuzzing, ya que en lugar de buscar directorios ocultos, te enfocarás en encontrar endpoints de API y probar sus parámetros.

## Endpoint

#### 1. APIs REST

- **Endpoints**: Utilizan URLs únicas para cada recurso, siguiendo una estructura jerárquica (ej. `/users` para una lista y `/users/123` para un usuario específico).
- **Parámetros**: Se usan para modificar las solicitudes. Pueden ser de **Query** (`?limit=10`), de **Path** (`/users/{id}`) o ir en el **cuerpo de la solicitud** (para crear o actualizar datos).
- **Descubrimiento**: Se pueden encontrar analizando la **documentación de la API** (como Swagger/OpenAPI), inspeccionando el **tráfico de red** (con herramientas como Burp Suite) o mediante **fuzzing de nombres de parámetros**.

#### 2. APIs SOAP

- **Endpoints**: Generalmente exponen un **único endpoint** URL. La operación específica a realizar se define dentro del mensaje XML enviado, no en la URL.
- **Parámetros**: Están definidos dentro del cuerpo del mensaje SOAP (un documento XML). La estructura completa de la API, sus operaciones y parámetros se describen en un archivo **WSDL** (Web Services Description Language).
- **Descubrimiento**: El método principal es el **análisis del archivo WSDL**. También se puede usar el **análisis de tráfico de red** y el **fuzzing** de los parámetros dentro de las solicitudes SOAP.

#### 3. APIs GraphQL

- **Endpoints**: Al igual que SOAP, suelen tener un **único endpoint** (comúnmente `/graphql`).
- **Queries y Mutations**: En lugar de diferentes URLs, se utiliza un lenguaje de consulta específico. Las **Queries** se usan para solicitar datos exactos y las **Mutations** para modificar datos (crear, actualizar, eliminar).
- **Descubrimiento**: El método más potente es la **introspección**, una función de GraphQL que permite consultar el esquema completo de la API para ver todas las queries, mutations y tipos de datos disponibles. También son útiles la **documentación** y el **análisis de tráfico de red**.

## Fuzzing API

- **Fuzzing de API:** Es una técnica que consiste en enviar de forma automatizada una gran cantidad de solicitudes con datos inesperados o malformados a los endpoints de una API. El objetivo es provocar errores, caídas o comportamientos anómalos que revelen vulnerabilidades de seguridad.
- **Fuzzing de Parámetros:** Se centra en inyectar valores inválidos en los parámetros de la API, ya sea en la URL, en las cabeceras o en el cuerpo de la solicitud, para encontrar fallos como inyecciones (SQL, comandos) o XSS.
- **Fuzzing de Formato de Datos:** Consiste en manipular la estructura de los datos enviados, como JSON o XML, para probar cómo la API maneja errores de formato y descubrir vulnerabilidades de procesamiento (parsing).
- **Fuzzing de Secuencia:** Prueba el orden, el tiempo y la lógica de una serie de llamadas a la API para encontrar fallos como condiciones de carrera (race conditions) o saltos en la autorización (authorization bypasses).

**Aplicación Práctica:**

- La sección muestra cómo usar un fuzzer (un script de Python) con un diccionario para descubrir endpoints que no están en la documentación oficial de la API. Al analizar los códigos de estado de las respuestas (`200 OK` para un endpoint válido, `404 Not Found` para uno inválido), se pueden encontrar superficies de ataque ocultas.

**A tener en cuenta:**

- Un código de estado `405 Method Not Allowed` indica que un endpoint existe, pero se está intentando acceder a él con un método HTTP incorrecto (por ejemplo, usando `GET` en lugar de `POST`). Esto también es un hallazgo útil durante el fuzzing.

### What is the value returned by the endpoint that the api fuzzer has identified?

usamos ffuf para esto de la siguiente manera

```
ffuf -u http://154.57.164.75:33513/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -ic
```

Y esto nos dara una salida

```
czcmdcvt                [Status: 200, Size: 22, Words: 1, Lines: 1, Duration: 276ms]
```

Basta con hacerle un curl a esta nueva url y obtendremos la flag

```
curl http://154.57.164.75:33513/czcmdcvt  
```

# Skill Assesment

#### ### After completing all steps in the assessment, you will be presented with a page that contains a flag in the format of HTB{...}. What is that flag?

Haciendo un fuzzing al dominio nos podemos percatar de dos directorios 

```
feroxbuster -u http://154.57.164.79:31719/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x .php,.html,.txt
```

Salida:

```
200      GET        1l        2w       13c http://154.57.164.79:31719/admin/index.php
200      GET        1l        8w       58c http://154.57.164.79:31719/admin/panel.php
```

Nos concentramos en panel php y lo visitamos

![[Panelphp.png]]

Nos sale solamente ese msj, entonces intentemos fuzzear el parametro que nos dice que verifiquemos

```
ffuf -u "http://154.57.164.79:31719/admin/panel.php?accessID=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -ic -c -fs 58
```

>[!note] 
>Tuve que buscar un poco de ayuda para dar con el resultado ya que necesitaba filtrar el tamaño de bytes de cada respuesta que es el parametro "-fs" que uso

Esto nos da el valor de accesssID, visitemos la pagina

![[AccessID.png]]

Sabiendo esto cambiaremos hacia donde apuntara la IP al dominio que nos estan dando
```
echo "IP fuzzing_fun.htb" | sudo tee -a /etc/hosts
```

Una vez hecho esto agregaremos una regla nueva a nuestro comando fuzz para buscar subdominios

```
ffuf -c -ic -t 100 -u http://154.57.164.78:42731 -H 'HOST:FUZZ.fuzzing_fun.htb' -w /usr/share/seclists/Discovery/Web-Content/common.txt -fw 20
```

>[! Note]
>Aqui tambien busque un poco de ayuda para filtrar el tamaño de palabras erroneas y que me salga en los resultados la correcta
>

Salida:

```
hidden                  [Status: 200, Size: 45, Words: 8, Lines: 1, Duration: 149ms]
```

Ahora agregamos este dominio nuevo nuestros host:

```
echo "154.57.164.78 hidden.fuzzing_fun.htb" | sudo tee -a /etc/hosts
```

Ahora visitemos el dominio usandolo con el puerto que nos da:

![[goodep.png]]

Hagamos fuzzing a ese nuevo directorio que nos dan

```
feroxbuster -u http://hidden.fuzzing_fun.htb:42731/godeep -w /usr/share/seclists/Discovery/Web-Content/common.txt -x .php,.html,.txt
```

Y esto nos revela un directorio nuevo:

```
301      GET        9l       28w      352c http://hidden.fuzzing_fun.htb:42731/godeep/stoneedge
```

Ahora hacemos lo siguiente:

```
eroxbuster -u http://hidden.fuzzing_fun.htb:42731/godeep/stoneedge/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x .php,.html,.txt -d 3
```

A este le aplicamos una recursividad de nivel 3 para encontrar posibles sub directorios escondidos

Salida:

```
301      GET        9l       28w      366c http://hidden.fuzzing_fun.htb:42731/godeep/stoneedge/bbclone/typo3 => http://hidden.fuzzing_fun.htb:42731/godeep/stoneedge/bbclone/typo3/
```

Skill assesment resuelto :)