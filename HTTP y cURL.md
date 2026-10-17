---
tags:
  - redes
  - http
  - https
  - curl
  - ciberseguridad
  - web
aliases:
  - HTTP
  - HTTPS
  - cURL
  - Métodos HTTP
  - Cabeceras HTTP
  - Códigos de estado HTTP
---

# HTTP y cURL

> [!abstract] Resumen
> **HTTP** (*Hyper Text Transfer Protocol*) es el protocolo con el que el cliente pide recursos a un servidor y este los devuelve. Usa el puerto **80** por defecto (443 en su variante cifrada, **HTTPS**). Esta nota reúne la estructura de una petición y respuesta, los **códigos de estado**, los **métodos**, las **cabeceras**, el funcionamiento de **HTTPS** y el uso práctico de **cURL** para interactuar con todo esto desde la terminal.

## Índice

- [[#Fundamentos]]
- [[#Estructura de una URL]]
- [[#Flujo de una petición HTTP]]
- [[#Petición y respuesta HTTP]]
- [[#Códigos de estado HTTP]]
- [[#Métodos HTTP]]
- [[#Cabeceras HTTP]]
- [[#HTTPS]]
- [[#cURL: referencia completa]]
- [[#DevTools del navegador]]

---

## Fundamentos

Gran parte de las páginas y servicios que se usan en Internet funcionan sobre **HTTP**: el cliente hace una petición al servidor, el servidor la procesa y devuelve el recurso solicitado. Por defecto usa el **puerto 80**, aunque puede cambiarse.

---

## Estructura de una URL

La URL (*Uniform Resource Locator*) permite acceder a los recursos a través de HTTP y describe la consulta con bastante detalle:

```
http://admin:password@inlanefreight.com:80/dashboard.php?login=true#status
```

| Componente | Ejemplo | Descripción |
| --- | --- | --- |
| **Esquema** | `http://` `https://` | Identifica el protocolo al que accede el cliente. Termina en `://` |
| **Información de usuario** | `admin:password@` | Opcional. Credenciales para autenticarse en el host, separadas por `:` y seguidas de `@` |
| **Host** | `inlanefreight.com` | Ubicación del recurso: un nombre de host o una dirección IP |
| **Puerto** | `:80` | Separado del host por `:`. Si no se indica, `http` usa **80** por defecto y `https` usa **443** |
| **Ruta** | `/dashboard.php` | El recurso al que se accede (archivo o carpeta). Sin ruta, el servidor devuelve su índice por defecto (p. ej. `index.html`) |
| **Cadena de consulta** | `?login=true` | Empieza con `?` y consiste en pares parámetro/valor. Varios parámetros se separan con `&` |
| **Fragmento** | `#status` | Lo procesa el navegador en el lado del cliente para ubicar una sección del recurso (p. ej. un encabezado) |

> [!info] Componentes mínimos
> No es necesario incluir todos los componentes. Los únicos imprescindibles son el **esquema** y el **host**.

> [!note] El fragmento no viaja al servidor
> Todo lo que va después de `#` se procesa **solo en el navegador** y **nunca se envía al servidor** en la petición HTTP. Por eso no sirve para pasar datos que el backend necesite leer.

---

## Flujo de una petición HTTP

Cuando el cliente escribe una URL por primera vez:

1. El navegador envía una consulta al **servidor DNS**, que resuelve el dominio a una dirección [[IPv4]] y la devuelve.
2. Con la IP obtenida, el navegador hace una petición **GET** al puerto HTTP (80) solicitando la **ruta raíz** (`/`).
3. El servidor recibe la petición, la procesa y responde, normalmente con `index.html`.
4. La respuesta incluye un **código de estado** (p. ej. `200 OK`) que indica si la petición se procesó correctamente.
5. El navegador **renderiza** el HTML recibido y lo presenta al usuario.

---

## Petición y respuesta HTTP

En una comunicación HTTP, el **cliente** hace la petición y el **servidor** devuelve la respuesta. Ambas incluyen detalles como el recurso solicitado, cabeceras y otras opciones.

### Petición HTTP

![[Peticion_http.png]]

Una petición incluye, entre otros datos, el **método**, la **ruta** (*path*), la **versión** de HTTP y las **cabeceras**.

### Respuesta HTTP

![[Pasted image 20261014122151.png]]

La respuesta incluye la versión de HTTP, el **código de estado** y también sus propias cabeceras. En la última línea se define el **cuerpo** de la respuesta, que suele ser HTML, pero también puede ser JSON, una imagen, una hoja de estilos o un documento (por ejemplo, un PDF).

> [!note] HTTP/1.x vs HTTP/2.x
> En las versiones 1.x de HTTP, las peticiones se envían en **texto plano**. En la versión 2.x se envían como **datos binarios**.

---

## Códigos de estado HTTP

Indican el resultado de la solicitud. Se agrupan en cinco clases:

| Clase | Descripción |
| --- | --- |
| `1xx` | Informativa. No afecta al procesamiento de la solicitud |
| `2xx` | La solicitud tuvo **éxito** |
| `3xx` | El servidor **redirige** al cliente |
| `4xx` | Solicitud incorrecta **por parte del cliente** (p. ej. un recurso que no existe o un formato incorrecto) |
| `5xx` | Problema **con el propio servidor** HTTP |

### Códigos más comunes

| Código | Descripción |
| --- | --- |
| `200 OK` | Solicitud exitosa; el cuerpo de la respuesta suele contener el recurso solicitado |
| `302 Found` | Redirige al cliente a otra URL. Por ejemplo, al panel de control tras un inicio de sesión exitoso |
| `400 Bad Request` | Se devuelve ante solicitudes mal formadas, como las que carecen de terminadores de línea |
| `403 Forbidden` | El cliente no tiene el acceso adecuado al recurso. También puede devolverse si el servidor detecta una entrada maliciosa |
| `404 Not Found` | El cliente solicita un recurso que no existe en el servidor |
| `500 Internal Server Error` | El servidor no puede procesar la solicitud |

---

## Métodos HTTP

Indican **qué acción** realiza la petición. En un pentest, también se usan junto con cURL para interactuar con el sitio y, si es vulnerable, modificar su contenido.

| Método | Descripción |
| --- | --- |
| `GET` | Solicita un recurso específico. Se pueden pasar datos adicionales mediante cadenas de consulta en la URL (`?param=value`) |
| `POST` | Envía datos al servidor (texto, PDF, binarios, etc.) en el **cuerpo** de la solicitud. Habitual en formularios, inicios de sesión y subida de archivos |
| `HEAD` | Solicita las cabeceras que devolvería un `GET`, sin el cuerpo. Se usa, por ejemplo, para comprobar el tamaño de un recurso antes de descargarlo |
| `PUT` | Crea o reemplaza por completo el recurso en la **ruta indicada**. Permitirlo sin los controles adecuados puede llevar a la subida de recursos maliciosos |
| `DELETE` | Elimina un recurso existente. Sin protección adecuada, puede provocar una **Denegación de Servicio (DoS)** al borrar archivos críticos |
| `OPTIONS` | Devuelve información sobre el servidor, como los métodos que acepta |
| `PATCH` | Aplica modificaciones **parciales** al recurso en la ubicación indicada |

> [!bug] Matiz sobre PUT
> La nota original describe `PUT` solo como "crea nuevos recursos". Según la especificación, `PUT` reemplaza **todo** el recurso en la URI indicada: si no existe, lo crea; si ya existe, lo **sustituye por completo**. Por eso suele usarse para **actualizar** (como en el ejemplo de `curl -X PUT .../city/london` visto antes), mientras que `POST` suele usarse para **crear** un recurso nuevo en una ruta que decide el servidor. `PATCH`, en cambio, modifica solo una parte del recurso sin reemplazarlo entero.

---

## Cabeceras HTTP

Son datos adicionales que viajan junto a cada petición y cada respuesta entre el cliente (navegador o cURL) y el servidor. No son el contenido en sí (como el HTML de una página), sino información de **contexto**: quién envía la petición, qué formato se espera, si hay que cachear algo, etc.

Cada cabecera tiene un nombre y uno o varios valores, separados por dos puntos. Tradicionalmente se agrupan en cinco categorías.

> [!note] Origen de esta clasificación
> Esta división en cinco partes viene de la especificación original de HTTP/1.1 (**RFC 2616**), ya obsoleta. La especificación vigente, **RFC 9110**, ya no agrupa las cabeceras así, sino por función (caché, autenticación, etc.). La división de abajo se mantiene solo como modelo mental para aprender más fácilmente.

### Cabeceras generales

Pueden aparecer tanto en peticiones como en respuestas. Describen el mensaje en sí, no su contenido.

| Cabecera | Ejemplo | Qué hace |
| --- | --- | --- |
| **Date** | `Date: Wed, 16 Feb 2022 10:38:44 GMT` | Fecha y hora en que se generó el mensaje. Lo ideal es que use UTC, para evitar confusión de zonas horarias |
| **Connection** | `Connection: close` | Indica si la conexión debe cerrarse tras la petición (`close`) o mantenerse abierta para reutilizarla (`keep-alive`) |
| **Cache-Control** | `Cache-Control: no-store` | Indica si el navegador o servidores intermedios pueden guardar una copia de la respuesta. Si trae datos sensibles (sesión, datos personales), se usa `no-store` para que no quede guardada en ningún lado |

### Cabeceras de entidad

Describen el contenido real que se envía (el "cuerpo" del mensaje). Aparecen sobre todo en respuestas y en peticiones que envían datos, como formularios.

| Cabecera | Ejemplo | Qué hace |
| --- | --- | --- |
| **Content-Type** | `Content-Type: text/html` | Indica el tipo de contenido enviado: página web, JSON, imagen, etc. El navegador la pone sola al hacer la petición; el servidor la usa para avisar qué tipo de contenido devuelve |
| **Content-Length** | `Content-Length: 385` | Tamaño en bytes del contenido enviado. El servidor la necesita para saber dónde termina el mensaje. Se genera automáticamente |
| **Content-Encoding** | `Content-Encoding: gzip` | Indica si los datos se comprimieron antes de enviarse, y con qué algoritmo |
| **Transfer-Encoding** | `Transfer-Encoding: chunked` | Indica cómo se "empaqueta" el contenido para enviarlo. Con `chunked`, el servidor puede empezar a enviar la respuesta sin saber de antemano su tamaño total. Si un proxy y el servidor final no coinciden en cómo manejar esta cabecera junto con `Content-Length`, puede abrirse una vulnerabilidad conocida como **request smuggling** |
| **Boundary** | `Content-Type: multipart/form-data; boundary=b4e4fbd93540` | No es una cabecera propia, sino un valor dentro de `Content-Type`. Sirve de separador cuando un mensaje trae varias partes, como al subir un archivo en un formulario |

### Cabeceras de petición

Las envía el cliente (navegador, cURL, etc.) hacia el servidor.

| Cabecera | Ejemplo | Qué hace |
| --- | --- | --- |
| **Host** | `Host: www.inlanefreight.com` | Indica a qué dominio se pide el recurso. Útil porque un mismo servidor puede alojar varios sitios, y es un dato de interés en un pentest: puede revelar otros sitios alojados ahí, o ser manipulada para ataques |
| **User-Agent** | `User-Agent: curl/7.77.0` | Indica qué programa o navegador hace la petición (y a veces el sistema operativo). Puede revelar bastante sobre el cliente |
| **Referer** | `Referer: http://www.inlanefreight.com/` | Indica desde qué página venía el cliente. No es un dato confiable al 100 %, porque se puede falsificar fácilmente |
| **Accept** | `Accept: */*` | Indica qué tipos de contenido puede entender el cliente. `*/*` significa "acepto cualquier tipo" |
| **Cookie** | `Cookie: PHPSESSID=b4e4fbd93540` | Lleva la información que el sitio guardó antes en el navegador (como la sesión iniciada). Se envía en cada petición para que el servidor sepa quién eres. También sirve para guardar preferencias o rastrear la navegación. Pueden ir varias cookies juntas, separadas por `;` |
| **Authorization** | `Authorization: Basic cGFzc3dvcmQK` | Otra forma de identificarse: credenciales o un token (p. ej. JWT). A diferencia de la cookie, el cliente arma y envía este valor en cada petición |
| **X-Forwarded-For** | `X-Forwarded-For: 203.0.113.5` | La agregan proxies o balanceadores de carga para dejar constancia de la IP real del cliente original. Como el cliente puede modificarla, a veces se usa para intentar saltarse bloqueos basados en IP |

### Cabeceras de respuesta

Las envía el servidor de vuelta al cliente.

| Cabecera | Ejemplo | Qué hace |
| --- | --- | --- |
| **Server** | `Server: Apache/2.4.41 (Ubuntu)` | Indica el software (y a veces la versión) que procesa la petición. Se suele recomendar ocultarla o simplificarla, para no dar pistas de más a un atacante |
| **Location** | `Location: https://www.inlanefreight.com/login` | Se usa cuando el servidor redirige al cliente a otra URL. Si se arma con datos manipulables por el usuario y no se valida bien, puede causar una redirección maliciosa (*open redirect*) |
| **Set-Cookie** | `Set-Cookie: PHPSESSID=b4e4fbd93540; Secure; HttpOnly; SameSite=Strict` | Indica al navegador que guarde una cookie. Puede llevar banderas de seguridad: `Secure` (solo viaja por HTTPS), `HttpOnly` (no se puede leer desde JavaScript, lo que ayuda contra robo de cookies vía XSS) y `SameSite` (limita cuándo se envía entre sitios distintos, como protección contra CSRF) |
| **WWW-Authenticate** | `WWW-Authenticate: Basic realm="localhost"` | Avisa al cliente qué tipo de autenticación necesita para acceder, normalmente junto con un `401 Unauthorized` |

### Cabeceras de seguridad

No es una categoría "oficial", sino un nombre de uso práctico para las cabeceras de respuesta que indican al navegador cómo comportarse de forma más segura.

| Cabecera | Ejemplo | Qué hace |
| --- | --- | --- |
| **Content-Security-Policy** | `Content-Security-Policy: script-src 'self'` | Indica al navegador desde dónde puede cargar scripts y otros recursos externos. Ayuda a evitar la inyección de código malicioso (XSS) |
| **Strict-Transport-Security** | `Strict-Transport-Security: max-age=31536000` | Obliga al navegador a usar siempre HTTPS con ese sitio. Evita que alguien intercepte la conexión y vea datos sensibles |
| **X-Content-Type-Options** | `X-Content-Type-Options: nosniff` | Indica al navegador que confíe en el `Content-Type` enviado por el servidor y no intente "adivinar" el tipo real del archivo. Sin esto, un archivo subido podría interpretarse como algo que no es, lo cual se ha usado en ataques |
| **X-Frame-Options** | `X-Frame-Options: DENY` | Controla si la página puede mostrarse dentro de un `iframe`, protegiendo contra *clickjacking*. Hoy se está reemplazando por una opción dentro de `Content-Security-Policy`, pero sigue usándose para dar soporte a navegadores antiguos |
| **Access-Control-Allow-Origin** | `Access-Control-Allow-Origin: https://www.inlanefreight.com` | Parte de **CORS**: indica qué otros sitios pueden leer la respuesta de esta petición. Configurarla mal (p. ej. permitir cualquier origen junto con credenciales) es una fuente común de vulnerabilidades |
| **Referrer-Policy** | `Referrer-Policy: origin` | Controla cuánta información se envía en la cabecera `Referer` al navegar de una página a otra. Ayuda a no filtrar URLs o datos sensibles sin querer |

> [!tip] TIP
> Pueden existir muchas más cabeceras, incluidas cabeceras personalizadas definidas por cada aplicación. La lista oficial y siempre actualizada la mantiene la **IANA** en su *HTTP Field Name Registry*.

---

## HTTPS

Una de las desventajas de HTTP es que los datos viajan en **texto plano**: si alguien ejecuta un ataque de intermediario (MITM), puede leer esa información. Para evitarlo se creó **HTTPS**, que cifra las comunicaciones y dificulta mucho ese tipo de ataque.

**Ejemplo de transferencia por HTTP** (usuario y contraseña visibles):

![[transf_http.png]]

**Ejemplo de transferencia por HTTPS** (todo cifrado bajo un mismo flujo):

![[transf_htttps.png]]

### Flujo HTTPS

Si se escribe `http://` en vez de `https://` para visitar un sitio que fuerza el uso de HTTPS:

1. El navegador hace primero una petición al puerto **80** (HTTP).
2. El servidor detecta esto y responde con un código **301 Moved Permanently**, redirigiendo al puerto **443** (HTTPS).
3. El cliente envía un paquete **Client Hello**.
4. El servidor responde con un **Server Hello** y ambos intercambian las claves para los certificados SSL/TLS.
5. El cliente verifica el certificado del servidor y, si aplica, envía el suyo.
6. Se inicia el *handshake* cifrado, confirmando que el cifrado y la transferencia funcionan correctamente.
7. La comunicación continúa como HTTP normal, pero ya **cifrada**.

> [!note] HSTS puede saltarse el paso HTTP
> El flujo anterior aplica a una primera visita sin `HSTS` (*Strict-Transport-Security*, ver tabla de cabeceras). Si el navegador ya conoce (por esa cabecera o por la lista de precarga de HSTS) que el sitio exige HTTPS, reescribe el esquema a `https://` **antes** de enviar ninguna petición, sin pasar por el puerto 80 ni por el `301`.

### cURL y HTTPS

Al usar cURL contra un sitio con un **certificado SSL inválido**, por defecto la herramienta **rechaza la conexión**, igual que haría cualquier navegador actual, precisamente para proteger contra ataques MITM. Si es necesario (por ejemplo, con un certificado autofirmado en un laboratorio), se puede **omitir esa verificación** con el parámetro `-k`:

```bash
curl -k https://<SERVER_IP>:<PORT>
```

> [!warning] Úsalo solo quien controle el riesgo
> Omitir la verificación del certificado con `-k` desactiva justamente la protección que evita los ataques MITM. Solo tiene sentido en entornos controlados, como laboratorios o máquinas de práctica, nunca contra un servicio en producción cuyo certificado no reconoces.

---

## cURL: referencia completa

**cURL** es una herramienta de línea de comandos para hacer peticiones a HTTP, entre otros protocolos. Es muy útil para automatización, scripts y pruebas manuales durante un pentest.

### Uso básico

Al pedir una dirección con cURL, no se renderiza como en un navegador: se obtiene el contenido en **formato crudo** (*raw*).

```bash
curl http://154.57.164.69:30295
```

Para **descargar** un recurso y guardarlo con su nombre original, se usa `-O`. Para elegir el nombre del archivo guardado, se usa `-o <nombre>`:

```bash
curl -O http://154.57.164.69:30295/download.php
curl -o archivo.php http://154.57.164.69:30295/download.php
```

Por defecto, `-O`/`-o` muestran una barra de progreso de la descarga. Para ocultarla, se añade `-s` (modo silencioso):

```bash
curl -O -s http://154.57.164.69:30295/download.php
```

El archivo descargado se guarda en la carpeta desde la que se ejecuta el comando.

### Tabla de parámetros

#cURL_commands

| Parámetro | Uso | Ejemplo |
| --- | --- | --- |
| `-v` | Muestra toda la petición y la respuesta con detalle | `curl -v http://<SERVER_IP>:<PORT>` |
| `-vvv` | Igual que `-v`, pero con aún más detalle | `curl -vvv http://<SERVER_IP>:<PORT>` |
| `-I` | Envía una petición `HEAD` y muestra solo las cabeceras de la respuesta | `curl -I http://<SERVER_IP>:<PORT>` |
| `-i` | Muestra las cabeceras junto con el cuerpo de la respuesta (p. ej. el HTML) | `curl -i http://<SERVER_IP>:<PORT>` |
| `-H` | Agrega cabeceras propias a la petición. Se puede repetir para añadir varias | `curl -H 'Authorization: Basic <token>' http://<SERVER_IP>:<PORT>/api.php/city/london` |
| `-A` | Forma rápida de establecer el `User-Agent` | `curl -A 'Mozilla/5.0' http://<SERVER_IP>:<PORT>` |
| `-u` | Proporciona credenciales de autenticación | `curl -u admin:password http://<SERVER_IP>:<PORT>` |
| `-b` | Establece una cookie en la petición (p. ej. tras autenticarse) | `curl -b 'session=<cookie_value>' http://<SERVER_IP>:<PORT>/api.php/city/london` |
| `-X POST` | Envía una solicitud `POST`, por convención para **crear** un recurso. Conviene indicar `Content-Type` | `curl -X POST http://<SERVER_IP>:<PORT>/api.php/city -d '{"city_name":"New_HTB_City","country_name":"HTB"}' -H 'Content-Type: application/json'` |
| `-X PUT` | Envía una solicitud `PUT`, por convención para **actualizar/reemplazar** un recurso. Conviene indicar `Content-Type` | `curl -X PUT http://<SERVER_IP>:<PORT>/api.php/city/london -d '{"city_name":"New_HTB_City","country_name":"HTB"}' -H 'Content-Type: application/json'` |
| `-X DELETE` | Envía una solicitud `DELETE`, para **borrar** un recurso | `curl -X DELETE http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City` |
| `-d` | Añade los datos que se envían en el cuerpo de la petición (con `-X POST` o `-X PUT`) | `curl -X POST http://<SERVER_IP>:<PORT>/api.php/city -d '{"city_name":"New_HTB_City"}'` |
| `-O` / `-o` | Descarga un recurso y lo guarda (con su nombre original o uno elegido) | `curl -O http://<SERVER_IP>:<PORT>/download.php` |
| `-s` | Modo silencioso: oculta la barra de progreso | `curl -O -s http://<SERVER_IP>:<PORT>/download.php` |
| `-k` | Omite la verificación del certificado SSL/TLS (ver [[#cURL y HTTPS]]) | `curl -k https://<SERVER_IP>:<PORT>` |
| `\| jq` | Pasa la salida por `jq` para dar formato legible al JSON | `curl http://<SERVER_IP>:<PORT>/api.php/city/london \| jq` |

> [!note] Content-Type por defecto
> Si se usa `-d` sin indicar `-H 'Content-Type: ...'`, cURL envía por defecto `application/x-www-form-urlencoded`. Si la API espera JSON, hay que indicar explícitamente `Content-Type: application/json`, o el servidor puede no interpretar bien el cuerpo.

### Ejemplo: leer datos de una API REST

Para leer datos de una API suele bastar con indicar la tabla o recurso y, opcionalmente, un término de búsqueda:

```bash
curl http://<SERVER_IP>:<PORT>/api.php/city/london
```

---

## DevTools del navegador

Otro recurso para ver peticiones y respuestas, aunque con menos detalle que `curl -v`. En la pestaña **Network**, al hacer clic en cualquier petición se puede ver:

- **Método, dominio, código de respuesta y recurso solicitado.**
- **Headers:** cabeceras de la petición y de la respuesta, con un botón **Raw** para verlas en formato crudo, sin agrupar.
- **Payload / Request:** el cuerpo enviado en la petición (por ejemplo, en un `POST`). También tiene un botón para verlo en formato **raw**, lo que permite confirmar en qué formato exacto se envían los datos (JSON, `form-data`, etc.), sin que el navegador los reformatee.
- **Cookies:** las cookies usadas en esa petición.

También permite obtener la **cookie de sesión** ya autenticada que, combinada con los métodos de cURL vistos antes (`-b`), permite seguir interactuando con la aplicación sin volver a indicar las credenciales en cada petición.
