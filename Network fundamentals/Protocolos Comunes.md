---
tags:
  - redes
  - protocolos
  - ciberseguridad
  - tcp
  - udp
  - icmp
  - voip
aliases:
  - Protocolos de red
  - Common Protocols
---

# Protocolos Comunes

> [!abstract] Resumen
> Los protocolos de Internet son reglas estandarizadas, definidas en los **RFC**, que especifican cómo deben comunicarse los dispositivos de una red. Garantizan un intercambio de información consistente y fiable, independientemente del hardware y software utilizado.

## Índice

- [[#Protocolo de Control de Transmisión (TCP)]]
- [[#Protocolo de Datagramas de Usuario (UDP)]]
- [[#ICMP]]
- [[#VoIP]]

---

Para que dos dispositivos se comuniquen necesitan un **canal de comunicación** (cableado o inalámbrico) y un conjunto de **protocolos estandarizados** que definan el formato y la estructura de los datos transmitidos. Los dos tipos principales de conexión son **TCP** y **UDP**.

Conocer bien estos protocolos (puertos, comportamiento y debilidades) es la base para trabajar con eficacia en enumeración y análisis de redes.

---

## Protocolo de Control de Transmisión (TCP)

TCP es un protocolo **orientado a la conexión** (_connection-oriented_). Establece una conexión virtual entre dos dispositivos antes de transmitir datos mediante el **Three-Way Handshake** (saludo de tres vías), y la mantiene hasta que la transferencia finaliza.

**Ejemplo: navegación web.**

1. El navegador envía una solicitud HTTP al servidor usando TCP.
2. El servidor responde con el código HTML, también por TCP.
3. El navegador renderiza el sitio.

Todo el proceso depende de que la conexión TCP se establezca y se mantenga hasta completar la transferencia. Por eso TCP es **fiable**, pero **más lento que UDP**: requiere sobrecarga adicional para establecer y mantener la conexión.

### Protocolos comunes sobre TCP

|Protocolo|Acrónimo|Puerto|Descripción|
|---|---|---|---|
|Telnet|Telnet|23|Servicio de inicio de sesión remoto|
|Secure Shell|SSH|22|Servicio de inicio de sesión remoto seguro|
|Simple Network Management Protocol|SNMP|161-162|Gestionar dispositivos de red|
|Hyper Text Transfer Protocol|HTTP|80|Transferir páginas web|
|Hyper Text Transfer Protocol Secure|HTTPS|443|Transferir páginas web seguras|
|Domain Name System|DNS|53|Búsqueda de nombres de dominio|
|File Transfer Protocol|FTP|20-21|Transferir archivos|
|Trivial File Transfer Protocol|TFTP|69|Transferir archivos|
|Network Time Protocol|NTP|123|Sincronizar relojes de computadora|
|Simple Mail Transfer Protocol|SMTP|25|Transferencia de correo electrónico|
|Post Office Protocol|POP3|110|Recuperar correos electrónicos|
|Internet Message Access Protocol|IMAP|143|Acceder a correos electrónicos|
|Server Message Block|SMB|445|Transferir archivos|
|Network File System|NFS|111, 2049|Montar sistemas remotos|
|Bootstrap Protocol|BOOTP|67, 68|Arranque (_bootstrap_) de computadoras|
|Kerberos|Kerberos|88|Autenticación y autorización|
|Lightweight Directory Access Protocol|LDAP|389|Servicios de directorio|
|Remote Authentication Dial-In User Service|RADIUS|1812, 1813|Autenticación y autorización|
|Dynamic Host Configuration Protocol|DHCP|67, 68|Configurar direcciones IP|
|Remote Desktop Protocol|RDP|3389|Acceso a escritorios remotos|
|Network News Transfer Protocol|NNTP|119|Acceder a grupos de noticias|
|Remote Procedure Call|RPC|135, 137-139|Llamar a procedimientos remotos|
|Identification Protocol|Ident|113|Identificar procesos de usuario|
|Internet Control Message Protocol|ICMP|0-255|Solucionar problemas de red|
|Internet Group Management Protocol|IGMP|0-255|Multidifusión (_multicasting_)|
|Oracle DB (Default/Alternative) Listener|oracle-tns|1521/1526|Listener por defecto/alternativo de Oracle; recibe solicitudes de los clientes Oracle|
|Ingres Lock|ingreslock|1524|Base de datos Ingres; también usado como _backdoor_ para ejecutar comandos remotos vía RPC|
|Squid Web Proxy|http-proxy|3128|Proxy web HTTP de caché y reenvío que acelera un servidor web cacheando solicitudes repetidas|
|Secure Copy Protocol|SCP|22|Copiar archivos de forma segura entre sistemas|
|Session Initiation Protocol|SIP|5060|Sesiones VoIP|
|Simple Object Access Protocol|SOAP|80, 443|Servicios web|
|Secure Socket Layer|SSL|443|Transferir archivos de forma segura|
|TCP Wrappers|TCPW|113|Control de acceso|
|Internet Security Association and Key Management Protocol|ISAKMP|500|Conexiones VPN|
|Microsoft SQL Server|ms-sql-s|1433|Conexiones de clientes a Microsoft SQL Server|
|Kerberized Internet Negotiation of Keys|KINK|892|Autenticación y autorización|
|Open Shortest Path First|OSPF|89|Enrutamiento|
|Point-to-Point Tunneling Protocol|PPTP|1723|Crear VPNs|
|Remote Execution|REXEC|512|Ejecutar comandos en computadoras remotas y devolver el resultado a la local|
|Remote Login|RLOGIN|513|Inicia una sesión de shell interactiva en una computadora remota|
|X Window System|X11|6000|Software y protocolo de red que provee una GUI para computadoras en red|
|Relational Database Management System|DB2|50000|RDBMS para almacenar, recuperar y gestionar datos estructurados en aplicaciones empresariales (sistemas financieros, CRM)|

Telnet, RLOGIN y REXEC transmiten en texto claro y no deberían exponerse. El puerto `1524` (`ingreslock`) se ha usado históricamente como backdoor, por lo que su aparición en un escaneo es un hallazgo relevante.

El "puerto" `0-255` de ICMP e IGMP en realidad es el **número de protocolo IP** (ICMP = 1, IGMP = 2), no un puerto TCP/UDP. Operan en la capa de red.

---

## Protocolo de Datagramas de Usuario (UDP)

UDP es un protocolo **sin conexión** (_connectionless_). No establece una conexión virtual previa: envía los paquetes al destino **sin verificar si fueron recibidos**.

**Ejemplo: streaming de video.** En plataformas como YouTube el video se transmite por UDP. Tolera cierta pérdida de datos y la velocidad importa más que la fiabilidad: perder algunos paquetes no afecta significativamente la calidad general. Por eso UDP es **más rápido que TCP**, pero **menos fiable**, ya que no garantiza que los paquetes lleguen a su destino.

### Protocolos comunes sobre UDP

|Protocolo|Acrónimo|Puerto|Descripción|
|---|---|---|---|
|Domain Name System|DNS|53|Resuelve nombres de dominio a direcciones IP|
|Trivial File Transfer Protocol|TFTP|69|Transferir archivos entre sistemas|
|Network Time Protocol|NTP|123|Sincroniza los relojes de las computadoras en una red|
|Simple Network Management Protocol|SNMP|161|Monitorea y gestiona dispositivos de red de forma remota|
|Routing Information Protocol|RIP|520|Intercambia información de enrutamiento entre routers|
|Internet Key Exchange|IKE|500|Intercambio de claves de Internet|
|Bootstrap Protocol|BOOTP|68|Arranque (_bootstrap_) de hosts en una red|
|Dynamic Host Configuration Protocol|DHCP|67|Asigna dinámicamente direcciones IP|
|Telnet|TELNET|23|Acceso remoto basado en texto|
|MySQL|MySQL|3306|Sistema de gestión de bases de datos de código abierto|
|Terminal Server|TS|3389|Acceso remoto por defecto de los Servicios de Terminal de Windows|
|NetBIOS Name|netbios-ns|137|Resuelve nombres NetBIOS a direcciones IP en una LAN|
|Microsoft SQL Server|ms-sql-m|1434|Servicio Microsoft SQL Server Browser|
|Universal Plug and Play|UPnP|1900|Descubrimiento y comunicación entre dispositivos en red|
|PostgreSQL|PGSQL|5432|Sistema de gestión de bases de datos objeto-relacional|
|Virtual Network Computing|VNC|5900|Sistema gráfico para compartir escritorios|
|X Window System|X11|6000-6063|Software y protocolo de red que provee una GUI en sistemas tipo Unix|
|Syslog|SYSLOG|514|Recopila y almacena mensajes de registro|
|Internet Relay Chat|IRC|194|Mensajería de texto en tiempo real|
|OpenPGP|OpenPGP|11371|Cifrar y firmar datos y comunicaciones|
|Internet Protocol Security|IPsec|500|Comunicación segura y cifrada; común en VPN para crear túneles seguros|
|Internet Key Exchange|IKE|11371|Cifrar y firmar datos y comunicaciones _(ver aviso)_|
|X Display Manager Control Protocol|XDMCP|177|Permite iniciar sesión remota en una computadora que ejecuta X11|

> [!bug] Inconsistencia en la fuente original
> La tabla original lista **IKE en el puerto 11371**, con la misma descripción que OpenPGP. Parece un error: `11371` corresponde al servidor de claves de **OpenPGP (HKP)**, mientras que **IKE usa UDP/500** (y UDP/4500 con NAT-T). Conviene verificarlo antes de citarlo en un writeup.

---

## ICMP

El **Internet Control Message Protocol (ICMP)** lo utilizan los dispositivos para comunicarse entre sí en Internet con fines de **reporte de errores** (_error reporting_) e **información de estado** (_status information_).

Existen dos versiones:

- **ICMPv4:** solo para IPv4. Es la versión original y sigue siendo la más común.
- **ICMPv6:** solo para IPv6. Incluye funcionalidades adicionales y aborda limitaciones de ICMPv4.

### Tipos de solicitud

|Tipo de solicitud|Descripción|
|---|---|
|Echo Request|Prueba si un dispositivo es alcanzable. Espera un _Echo Reply_. `tracert` (Windows) y `traceroute` (Linux) envían siempre solicitudes de eco ICMP|
|Timestamp Request|Determina la hora en un dispositivo remoto|
|Address Mask Request|Solicita la máscara de subred de un dispositivo|

### Tipos de mensaje

|Tipo de mensaje|Descripción|
|---|---|
|Echo Reply|Respuesta a un _Echo Request_|
|Destination Unreachable|El dispositivo no puede entregar un paquete a su destino|
|Redirect|Un router indica a un dispositivo que use un router diferente|
|Time Exceeded|El paquete tardó demasiado en llegar a su destino|
|Parameter Problem|Hay un problema con la cabecera del paquete|
|Source Quench|El dispositivo recibe paquetes demasiado rápido; sirve para ralentizar el flujo|

### Time-To-Live (TTL)

El **TTL** es un campo de la cabecera del paquete que limita su vida útil en la red y evita que circule indefinidamente en caso de _routing loops_. Cada router que atraviesa el paquete **decrementa el TTL en 1**; al llegar a **0**, el router descarta el paquete y envía un mensaje **Time Exceeded** al remitente.

El TTL también permite estimar la **distancia en saltos** (_hops_) hasta el destino. Por ejemplo, un `ping` con **TTL 122** puede indicar un sistema **Windows** (TTL por defecto 128) a **6 saltos** de distancia (128 − 122 = 6).

Como cada sistema operativo suele usar un TTL por defecto distinto, también sirve para **estimar el sistema operativo**:

|Sistema operativo|TTL por defecto|
|---|---|
|Windows (2000/XP/2003/Vista/10)|128|
|macOS y Linux|64|
|Solaris|255|

> [!warning] No es concluyente
> El usuario puede modificar el TTL por defecto, por lo que este método no debe considerarse definitivo. Úsalo solo como indicio inicial.

---

## VoIP

**Voice over Internet Protocol (VoIP)** es un método para transmitir comunicaciones de voz y multimedia mediante una conexión de banda ancha en lugar de una línea telefónica tradicional. Ejemplos: Skype, WhatsApp, Google Hangouts, Slack y Zoom.

### Puertos habituales

|Puerto|Protocolo|Notas|
|---|---|---|
|TCP/5060|SIP|Sesiones VoIP|
|TCP/5061|SIP|Variante con cifrado (TLS)|
|TCP/1720|H.323|Conjunto de estándares para comunicación multimedia sobre redes de paquetes. Menos utilizado que SIP|

### SIP (Session Initiation Protocol)

SIP es un **protocolo de señalización** para iniciar, mantener, modificar y terminar sesiones en tiempo real (video, voz, mensajería y otros servicios) entre dos o más puntos finales. Funciona mediante solicitudes y métodos:

|Método|Descripción|
|---|---|
|`INVITE`|Inicia una sesión o invita a otro punto final a participar|
|`ACK`|Confirma la recepción de una solicitud `INVITE`|
|`BYE`|Termina una sesión|
|`CANCEL`|Cancela una solicitud `INVITE` pendiente|
|`REGISTER`|Registra un agente de usuario (UA) SIP con un servidor SIP|
|`OPTIONS`|Solicita información sobre las capacidades de un servidor o UA SIP (tipos de medios soportados, etc.)|

### Divulgación de información

> [!danger] Enumeración de usuarios
> SIP permite **enumerar usuarios existentes** (_user enumeration_), lo que puede servir para determinar la disponibilidad de un usuario, conocer sus capacidades o servicios, y preparar ataques de fuerza bruta (_brute-force_) contra sus cuentas.

Una de las formas de enumerar es la solicitud `OPTIONS`, que permite sondear un servidor o UA para conocer los **códecs** que decodifica, los **tipos de medios** soportados y otros detalles, o simplemente para probar su conectividad y disponibilidad.

Durante el análisis también puede aparecer un archivo `SEPxxxx.cnf`, donde `xxxx` es un identificador único. Es un archivo de configuración de **Cisco Unified Communications Manager** (antes _Cisco CallManager_) que define los ajustes de un **Cisco Unified IP Phone**: modelo del teléfono, versión del firmware, configuración de red y otros detalles. Su exposición constituye una fuga de información útil para el reconocimiento.

---

## Referencia rápida: TCP vs UDP

| Característica | TCP                                         | UDP                       |
| -------------- | ------------------------------------------- | ------------------------- |
| **Conexión**   | Orientado a conexión (Three-Way Handshake)  | Sin conexión              |
| **Fiabilidad** | Alta, entrega garantizada                   | Sin garantía de entrega   |
| **Velocidad**  | Más lento (mayor sobrecarga)                | Más rápido                |
| **Uso típico** | Web, correo, SSH, transferencia de archivos | Streaming, DNS, DHCP, NTP |
