
## Reconocimiento activo y pasivo 

Al momento que nosotros un reconocimiento a un objetivo ya sea para hacer pruebas de pentester y para obtener informacion existen dos 2 tipos el actrivo y el pasivo 

El activo es como interactuamos con la pagina por ejemplo haciendo uso de nmap podemos ver versiones de servicios, escaneos de puertos o trafico de red (corregir si no) al igual con curl de ver cabeceras y este tipo de informacion este es menos discreto pero garantiza que la informacion que saquemos este comprobada por nosotros

Por otro lado el pasivo es cuando no interactuamos directamente con ella es decir vemos perfiles de linkedin, facebook, buscamos empleados para ver su informacion o tambien usar herramientas web como lo seria wayback machine o ver codigo publico en paginas como github y ver si no hay credenciales o informacion dentro de estos reposistorios 

### Comandos Comunes de dig

| Comando                         | Descripción                                                                                                                                                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dig domain.com`                | Realiza una búsqueda predeterminada de registro A para el dominio.                                                                                                                                                                  |
| `dig domain.com A`              | Recupera la dirección IPv4 (registro A) asociada con el dominio.                                                                                                                                                                    |
| `dig domain.com AAAA`           | Recupera la dirección IPv6 (registro AAAA) asociada con el dominio.                                                                                                                                                                 |
| `dig domain.com MX`             | Encuentra los servidores de correo (registros MX) responsables del dominio.                                                                                                                                                         |
| `dig domain.com NS`             | Identifica los servidores de nombres autoritativos para el dominio.                                                                                                                                                                 |
| `dig domain.com TXT`            | Recupera cualquier registro TXT asociado con el dominio.                                                                                                                                                                            |
| `dig domain.com CNAME`          | Recupera el registro de nombre canónico (CNAME) para el dominio.                                                                                                                                                                    |
| `dig domain.com SOA`            | Recupera el registro de inicio de autoridad (SOA) para el dominio.                                                                                                                                                                  |
| `dig @1.1.1.1 domain.com`       | Especifica un servidor de nombres específico para consultar; en este caso 1.1.1.1                                                                                                                                                   |
| `dig +trace domain.com`         | Muestra la ruta completa de la resolución de DNS.                                                                                                                                                                                   |
| `dig -x 192.168.1.1`            | Realiza una búsqueda inversa en la dirección IP 192.168.1.1 para encontrar el nombre de host asociado. Es posible que necesites especificar un servidor de nombres.                                                                 |
| `dig +short domain.com`         | Proporciona una respuesta corta y concisa a la consulta.                                                                                                                                                                            |
| `dig +noall +answer domain.com` | Muestra solo la sección de respuesta de la salida de la consulta.                                                                                                                                                                   |
| `dig domain.com ANY`            | Recupera todos los registros DNS disponibles para el dominio (Nota: Muchos servidores DNS ignoran las consultas `ANY` para reducir la carga y prevenir abusos, según el [RFC 8482](https://datatracker.ietf.org/doc/html/rfc8482)). |
## WHOIS

Este es un protocolo de consulta y respuesta lo que whois es basicamente darle un nombre de dominio y este desplegara informacion relevante de este sitio objetivo la informacion que nos muestra puede ser la siguiente

- `Domain Name`: El propio nombre de dominio (p. ej., example.com)
- `Registrar`: La empresa donde se registró el dominio (p. ej., GoDaddy, Namecheap)
- `Registrant Contact`: La persona u organización que registró el dominio.
- `Administrative Contact`: La persona responsable de la gestión del dominio.
- `Technical Contact`: La persona que se ocupa de los problemas técnicos relacionados con el dominio.
- `Creation and Expiration Dates`: Cuándo se registró el dominio y cuándo está previsto que expire.
- `Name Servers`: Servidores que traducen el nombre de dominio a una dirección IP.

Aveces puede o no tener todas las cabeceras si no estan proporcionadas por el sitio, a nosotros como personas en desarrollo para pentesters lo que nos interesa es la informacion de contactos o perfiles que nos da ya que se podrian hacer campañas de phising o alguna ingeniera social para vulnerar esta parte, asi como tambien detalles tecnicos de servidores asi conocer su infrestructura, tambien podriamos acceder a whoisfreaks que basicamente es como un timeline para ver que tanto cambio la pagina y saber su evolucion}

## Enumeracion de subdominios

Normalmente siempre interactuamos con el dominio principal pero algunas paginas o aplicaciones web tienes subdominios ya se ocultos porque tiene informacion sensible o estan probando algo nuevo para implementarlo al dominio principal para enumerar subdominios existe la forma pasiva y activa 

La forma pasiva consiste en hacer un ataque de fuerza bruta con una wordlist empleando herramientas como lo seria ffuf esta forma alerta al servidor y es menos discreta sin embargo esta garantizado que podremos ver los subdominios que existen 

La forma pasiva es buscar en navegadores o en foros sin interactuar con el objetivo esta forma es mas discreta pero esta no garantiza que encontramos todos los subdominios que tenga la pagina objetivo

## Transferencia de zona DNS

#### Que es?
Basicamente es la transferencia de todos los registros DNS dentro de una zona (dominio y sus subdominions) de una server a otro, esto importante para que entre servidores haya consistencia y la reduncia correcta pero si esta transferencia de zona no se asegura correctamente algun tercero podria interceptar y ver diminions y subdominios

#### Proceso
1. `Petición de transferencia de zona (AXFR)`: El servidor DNS secundario inicia el proceso enviando una petición de transferencia de zona al servidor primario. Esta petición suele utilizar el tipo AXFR (transferencia de zona completa, _Full Zone Transfer_).
2. `Transferencia del registro SOA`: Al recibir la petición (y potencialmente autenticar al servidor secundario), el servidor primario responde enviando su registro de inicio de autoridad (SOA, _Start of Authority_). El registro SOA contiene información vital sobre la zona, incluido su número de serie, que ayuda al servidor secundario a determinar si los datos de su zona están actualizados.
3. `Transmisión de registros DNS`: El servidor primario transfiere entonces todos los registros DNS de la zona al servidor secundario, uno por uno. Esto incluye registros como A, AAAA, MX, CNAME, NS y otros que definen los subdominios, servidores de correo, servidores de nombres y otras configuraciones del dominio.
4. `Transferencia de zona completada`: Una vez que todos los registros han sido transmitidos, el servidor primario señala el final de la transferencia de zona. Esta notificación informa al servidor secundario de que ha recibido una copia completa de los datos de la zona.
5. `Acuse de recibo (ACK)`: El servidor secundario envía un mensaje de acuse de recibo (_acknowledgement_) al servidor primario, confirmando la recepción y el procesamiento correctos de los datos de la zona. Esto completa el proceso de transferencia de zona.


Vulnerabilidad 

Estos aunque sirvan para una optima gestion del DNS si esta mal configurado puede significar una importante vulnerabilidad

De aqui un atacante podria sacar alguna informacion valiosa que nos afecte, revela un mapa completo de la infrestructura del objetivo como lo puede ser 

- Subdominios: aqui sale toda la lista de subdominions que existen
- Direccion IP: Las dirreciones IP de cada sundominio asi el atacante puede saner objetivos potenciales
- Registros de servidores de nombres: Aqui el atacante podria ver malas practicas de configuracion, proveedor de alojamiento o detalles sobre los servidores de nombres autoritativos

Para evitar estos es importante configurar la transferencia de zona entre servidores para que cuando se haga solo sean a servidores de confianza, tambien evitar malas practicas de configuracion por eso son importante porque aunque fallen revelan informacion de su configuracion y asi nosotros evitar que alguien la intercepte sanitizando malas configuracion 

## VHOST

Un host virtual es un host que puede tener dentro varios dominios o aplicaciones web en un unico servidor esto por el vhost que les permite diferencia entre dominios y subdominios o aplicaciones web 

Funciona porque aprovechan la cabecera del HTTP host

La diferencia entre un subdominio entre un vhost es que el subdominio es comi una extension de un dominio principal apuntan a la misma direccion ip del dominio principal y sirven para organizar secciones o servicios

Un host virtual son configuraciones dentro de un servidor web estos pueden tener varias aplicaciones web o sitios web en un unico servidor, se pueden asociar a dominios de nivel superioro subdominios, estos pueden tener su propia configuracion permitiendo el control de como se manejan las solicitudes

Tipos de alojamiento 

Basado en nombres: este utiliza la cabecera del host http es el que se usa por su flexibilidad, rentabilidad y facil de configurar. tambien porquer es compatible con la mayoria de servidores web pero requiere que el servidor sea comaptible con el alojamiento web y tiene ciertas limitaciones con el protocolo ssl/tls

Basado en IP: Este no es muy convencial ya que se necesita ip para cada sitio web alojado en el servidor lo que puede ser costoso y de dificil escalabilidad

Basado en puertos: Este puede usar una misma direccion ip pero cada sitio usa un puerto diferente es facil de usar ni comun, aparte los usuarios aveces tendria que especificar el puerto en la url 


## Certificados SSL/TLS

En internet la seguridad es muy fragio en sitios web por ello un importante pilar para la confianza son los protocolos SSL/TLS(Secure Sockets Layer/Transport Layer Security) que estos son certificados que cifran la conexion entre tu navegador y un sitio web. En el centro de estos se encuentra en el certificado digital, que esta basicamente hace que sea verificable la identidad de un sitio we para asi permitir la comunicacion segura y cifrada

## Registros de transparencia de certificados

Estos es una biblioteca por donde pasan los certificados permitiendo que cualquiera pueda verlos asi si una organizacion sube un certificado y alguien lo revisa estando todo correcto no pasa nada pero si este llegase a tener algo malicioso dentro recibe una penalizacion aquel que lo subio perdiendo asi tambien confianza, estos sitios lo mantienen organizaciones independientes asi mantenerlos libres para que cualquiera los pueda ver, esto sirve para 3 principales propositos

- Deteccion temprana de certificados fraudulentos: Aqui permite verificar si hay certificados fraudulentos, detectarlos permite revocarlos antes de que se puedan usar con fines maliciosos
- Rendicion de cuentas para autoridades de certificacion: Se regula si un agente de estos esta haciendo emision de certificados fraudulentos, esto se hacen publicos, para que esto llegue a una sancion o perdida de confianza
- Fortalecer PKI: Ayuda a aumentar la seguridad de las PKI web al dar un mecanismo de supervision publica y verificacion de certificados

Todo esto nos sirve porque como ventaja ya que una busqueda de dominios o subdominios por medio de fuerza bruta puede sernos limitada ya sea por nuestra wordlist, en los regustros de certificados podemos ver cuales fueron emitidos para los dominios y sus subdomions de nuestro, tambien pueden revelarnos subdominions antiguos o que ya no tienen soporte en alguna de sus tecnologias y son candidatas a explotaciones por su vulnerabilidad 

## Crawling 

Este es un proceso automatizado en navegare por www. Esto son en esencia bots que utilizan algoritmos para descubrir o indexar paginas haciendo que sean accesibles desde un navegador o para otros fines para su analisis y reconocimiento web

Su funcionalidad es simple comenzamos en la pagina principal del objetivo y ahi vemos 2 links asi que el crawling entra  al link 1, una vez dentro ve 2 links mas, entra a l otro link asi sucesivamente hasta visitar todos los links de la pagina objetivo

Para esto sirven 2 tipos de rastreo 

- Rastreo de anchura: Esta empieza en la url semilla (pagina principal) y visita todos loa enlaces que hay en esta y una vez acabado esto si hubieran links dentro visita todas las que haya en cada una antes de irse al fondo de la pagina
- Rastreo por profundidad: En este no visita todos los links de la url semilla lo que hace es que hagarra el primer link y revisa si hay mas dentro si  encuentra revisa ese link asi hasta que ya no quede ninguno por explorar

Esto nos sirve para saber un par de cosas

- Links: Aqui podemos encontrar 2 tipo los internal links que son links que contienen paginas dentro de un mismo sitio y tambien los external links que son de otros sitios al recopilar esto podemos trazar un mapa o ruta para saber como esta hecha las conexiones de este sitio objetivo
- Comentarios: Estos los podemos encontrar en la secciones de foros o blogs asi sin darse cuenta algun usuario podria revelar algo valioso, como una pagina o software desactualizado
- Metadatos: Aqui sin datos de la pagina como comentarios, encabezados o titulos, fechas, nombres de autor, descripciones o palabras clave
- Documentos sensibles: Los rastradeadores podrian inclsuo archivos si se les configura para esto asi poder encontrar documentos que tengan que ver por ejemplo con el backup, archivos de configuracion, claves API, contraseñas entre muchos otros que pongan en riesgo la integridad de la pagina


## Robots.txt

Este es un archivo que sirve para para decirle a los rastradeadores de motores de busqueda a que carpetas entrar y cuales no, este archivo recide en el directorio raiz de la pagina web usando parametros podemos definir a donde no pueden entrar, a cuales si, retrasos en solicitudes para no sobrecargar el sitio, y propocionar una mapa xml para mejorar el rastreo y la indexacion

En el reconocimiento web saber a que rutas entrar nos proporciona cuales estan ocultas y saber a cuales llegar suponiendo que tiene  informacion valiosa, mapear la estructura del sitio web analizando las rutas permitidas y las que no estan, detectar trampas para rastreadores algunos archivo robots tiene honeypot que basicamente sirven para que rastradeadores malisiosos se dirjan hacia ahi. esto nos ayuda a saber la seguridad y las medidas defensivas de nuestro objetivo 

## Well Know

- **Directorio Estandarizado:** El `.well-known` es un directorio estandarizado ubicado en la raíz de un sitio web (en la ruta `/.well-known/`). Su propósito es centralizar metadatos y archivos de configuración importantes de una manera predecible.
- **Registro IANA:** La `Internet Assigned Numbers Authority` (IANA) mantiene un registro oficial de los diferentes URIs que pueden existir dentro de este directorio, como `security.txt` (para reportar vulnerabilidades) o `openid-configuration` (para configuraciones de autenticación).

**Aplicación Práctica:**

- En el reconocimiento web, buscar en el directorio `.well-known` es una técnica valiosa para descubrir endpoints ocultos y detalles de configuración. Por ejemplo, al encontrar un archivo `openid-configuration`, un pentester puede obtener información crucial sobre el sistema de autenticación, como los endpoints de autorización y de tokens, las claves criptográficas utilizadas y los algoritmos soportados.

**A tener en cuenta:**

- La información encontrada en estos archivos, especialmente en `openid-configuration`, puede revelar directamente la arquitectura de seguridad de una aplicación y ofrecer múltiples vías para realizar pruebas más profundas durante un test de penetración.

## Automatización del Reconocimiento

- **eneficios de la Automatización:** Automatizar el reconocimiento mejora la `eficiencia`, `escalabilidad` y `consistencia`. Permite analizar muchos objetivos de forma más rápida y precisa que con métodos manuales, asegurando que no se omita información importante.
- **Frameworks de Reconocimiento:** Son conjuntos de herramientas que integran múltiples tareas de reconocimiento en un solo lugar. La sección presenta varios, como `FinalRecon`, `Recon-ng` y `theHarvester`, diseñados para centralizar la recopilación de información.

**Aplicación Práctica:**

- La sección se enfoca en **FinalRecon**, una herramienta de Python que puede realizar una amplia gama de tareas, como:
    - Analizar cabeceras HTTP (`--headers`).
    - Realizar búsquedas Whois (`--whois`).
    - Enumerar subdominios (`--sub`) y directorios (`--dir`).
    - Realizar un escaneo completo con la opción `--full`.