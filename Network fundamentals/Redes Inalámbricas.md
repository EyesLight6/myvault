---
tags:
  - redes
  - wifi
  - wireless
  - ciberseguridad
  - wep
  - wpa
aliases:
  - Wireless Networks
  - Seguridad WiFi
---

# Redes Inalámbricas

> [!abstract] Resumen
> Las redes inalámbricas conectan dispositivos (portátiles, smartphones, tabletas) entre sí y con Internet mediante **radiofrecuencia (RF)**, sin necesidad de cables. Su seguridad depende de los protocolos de cifrado y autenticación utilizados, y varios de ellos (como WEP) presentan debilidades explotables.

## Índice

- [[#Fundamentos]]
- [[#Conexión WiFi]]
- [[#Handshake de desafío-respuesta de WEP]]
- [[#Características de seguridad]]
- [[#Protocolos de cifrado]]
- [[#Protocolos de autenticación]]
- [[#Ataque de desasociación]]
- [[#Fortalecimiento de redes inalámbricas]]

---

## Fundamentos

Cada dispositivo de una red inalámbrica tiene un **adaptador inalámbrico** que convierte los datos en señales de RF y las envía por el aire. Los demás dispositivos reciben esas señales con sus propios adaptadores y las convierten de nuevo a un formato utilizable.

El alcance depende de la tecnología utilizada:

| Tipo de red | Tecnología | Alcance |
| --- | --- | --- |
| **LAN** (Local Area Network) | WiFi | Área pequeña (hogar u oficina pequeña), unos 100 metros |
| **WWAN** (Wireless Wide Area Network) | Datos móviles (3G, 4G LTE, 5G) | Ciudad o región entera |

Para conectarse, un dispositivo debe estar **dentro del alcance** y configurado con los ajustes correctos: nombre de la red y contraseña.

### Comunicación en una red WiFi

La comunicación se realiza por RF en las bandas de **2.4 GHz** o **5 GHz**:

1. El dispositivo se comunica con el **Punto de Acceso Inalámbrico (WAP, Wireless Access Point)** para solicitar permiso de transmisión.
2. El WAP, un dispositivo central como un router, conecta la red inalámbrica con la red cableada y controla el acceso.
3. Con el permiso concedido, el dispositivo envía los datos como señales de RF.
4. Los adaptadores de los demás dispositivos los reciben, los convierten y los entregan a la aplicación o sistema correspondiente.

La intensidad de la señal y su alcance dependen de la **potencia del transmisor**, la **presencia de obstáculos** y la **densidad del ruido de RF** del entorno. Para garantizar una comunicación fiable, WiFi emplea **espectro ensanchado** (*spread spectrum transmission*) y **corrección de errores** (*error correction*).

---

## Conexión WiFi

El dispositivo debe conocer el nombre de la red (**SSID**, Service Set Identifier) y la contraseña. Para conectarse al router utiliza el protocolo **IEEE 802.11**, que define cómo se comunican los dispositivos inalámbricos entre sí y con los WAP.

Para unirse a la red, el dispositivo envía una **trama de solicitud de asociación** (*association request*) al WAP. Esta trama contiene, entre otros, los siguientes campos:

| Campo | Descripción |
| --- | --- |
| **Dirección MAC** | Identificador único del adaptador inalámbrico del dispositivo |
| **SSID** | Nombre de la red WiFi |
| **Tasas de datos compatibles** | Lista de las tasas con las que el dispositivo puede comunicarse |
| **Canales compatibles** | Lista de los canales (frecuencias) en los que puede comunicarse |
| **Protocolos de seguridad compatibles** | Lista de protocolos que puede utilizar, como WPA2/WPA3 |

Con esta información el dispositivo configura su adaptador y se conecta al WAP, que actúa como **puerta de enlace** hacia la red cableada e Internet.

El SSID puede **ocultarse** deshabilitando su difusión, de modo que los dispositivos que busquen redes no lo identifiquen. Sin embargo, sigue siendo posible encontrarlo en el **paquete de autenticación**.

Además de 802.11, en una red WiFi se usan otros protocolos como **TCP/IP** (comunicación), **DHCP** (asignación de direcciones IP) y **WPA2** (seguridad).

---

## Handshake de desafío-respuesta de WEP

El *challenge-response handshake* es el proceso por el cual un WAP y un cliente establecen una conexión segura en una red que usa **WEP**, mediante el intercambio de paquetes para autenticar al dispositivo.

| Paso | Quién | Descripción |
| --- | --- | --- |
| 1 | Cliente | Envía un paquete de solicitud de asociación al WAP para pedir acceso |
| 2 | WAP | Responde con un paquete de respuesta de asociación que incluye una **cadena de desafío** |
| 3 | Cliente | Calcula la respuesta al desafío con la **clave secreta compartida** y la envía al WAP |
| 4 | WAP | Calcula la respuesta esperada con la misma clave y envía un paquete de respuesta de autenticación |

### CRC (Cyclic Redundancy Check)

Como algunos paquetes pueden perderse o corromperse, WEP integra una **suma de verificación (CRC)**, un mecanismo de detección de errores:

- Se calcula un valor CRC para cada paquete a partir de sus datos.
- El destino lo **recalcula** al recibir el paquete y lo compara con el original.
- Si coinciden, los datos llegaron sin errores; si no, se han corrompido y deben **retransmitirse**.

El diseño del CRC tiene un **fallo** que permite descifrar un único paquete sin conocer la clave de cifrado. Según el material de origen, esto se debe a que el CRC se calcula sobre los datos en **texto plano** (*plaintext*) y no sobre los cifrados, lo que permite deducir el contenido del paquete aunque esté cifrado.

---

## Características de seguridad

Las redes WiFi incluyen varias características para evitar el acceso no autorizado y garantizar la **privacidad** e **integridad** de los datos:

- **Cifrado**
- **Control de acceso**
- **Cortafuegos**

**Cifrado.** Protege la confidencialidad de los datos. Los algoritmos más comunes en WiFi son **WEP** (Wired Equivalent Privacy), **WPA2** (Wi-Fi Protected Access 2) y **WPA3** (Wi-Fi Protected Access 3).

**Control de acceso.** Por defecto, las redes permiten unirse a dispositivos autorizados mediante métodos de autenticación específicos. Estos métodos pueden modificarse exigiendo una contraseña o un identificador único, como la dirección MAC.

**Cortafuegos (*firewall*).** Sistema que controla el tráfico entrante y saliente según reglas de seguridad predeterminadas. Los routers WiFi suelen traer uno integrado que bloquea tráfico entrante desde Internet.

---

## Protocolos de cifrado

**WEP** y **WPA** son protocolos de cifrado que aseguran los datos transmitidos en una red WiFi. WPA puede usar distintos algoritmos, entre ellos **AES** (Advanced Encryption Standard).

### WEP

WEP cifra los datos con una clave de **40 o 104 bits**, mientras que WPA con AES usa una clave de **128 bits**. Las claves más largas ofrecen un cifrado más robusto y resistente a ataques.

WEP presenta las siguientes debilidades:

- Es vulnerable a varios ataques que permiten descifrar los datos transmitidos.
- Usa el algoritmo de cifrado **RC4**, lo que lo hace vulnerable.
- **No es compatible** con dispositivos y sistemas operativos recientes.
- Se considera **inseguro** y obsoleto.
- Usa una **clave compartida** tanto para el cifrado como para la autenticación.

Existen dos versiones:

- **WEP-40 / WEP-64**
- **WEP-104**

La clave se divide en un **Vector de Inicialización (IV)** y una **clave secreta**. El IV es un valor pequeño que se incluye en la **cabecera del paquete** junto con los datos cifrados y sirve para que cada clave sea única. La clave secreta es una serie de bits aleatorios usada para cifrar.

| Protocolo | IV | Clave secreta |
| --- | --- | --- |
| WEP-40 / WEP-64 | 24 bits | 40 bits |
| WEP-104 | 24 bits | 104 bits |

> [!bug] Corrección respecto a la fuente
> El texto original indica que WEP-104 tiene una clave secreta de **80 bits**, lo cual es incorrecto y además contradice su propia descripción de "clave de 104 bits". La clave secreta de WEP-104 es de **104 bits**, que junto con el IV de 24 bits suman 128 bits en total (igual que WEP-64 = 24 + 40).

Dado que el IV es **relativamente pequeño** (24 bits), se le puede aplicar **fuerza bruta** probando cada combinación posible hasta determinar el valor correcto. Con él se pueden descifrar los datos del paquete, accediendo a lo transmitido por la red y comprometiendo su seguridad.

### WPA

WPA ofrece un nivel de seguridad muy superior y no es susceptible a los mismos ataques que WEP. Usa métodos de autenticación más seguros:

- **PSK** (Pre-Shared Key)
- Servidor de autenticación **802.1X**

Es compatible con la mayoría de dispositivos y sistemas operativos. Toda red inalámbrica, especialmente en infraestructuras críticas como oficinas, debería implementar **al menos WPA2, o preferiblemente WPA3**.

---

## Protocolos de autenticación

**LEAP** (Lightweight Extensible Authentication Protocol) y **PEAP** (Protected Extensible Authentication Protocol) autentican dispositivos en una red inalámbrica y suelen usarse junto con WEP o WPA como capa adicional de seguridad. Ambos se basan en **EAP** (Extensible Authentication Protocol), un marco de autenticación usado en diversos contextos de red.

| Protocolo | Cómo asegura la autenticación | Resultado |
| --- | --- | --- |
| **LEAP** | Usa una **clave compartida** para cifrado y autenticación | Si la clave se compromete, es relativamente fácil obtener acceso a la red |
| **PEAP** | Usa un **túnel TLS** (Transport Layer Security) con **certificado digital** que protege el proceso | Protección más robusta y mayor resistencia a ataques |

### TACACS+

**TACACS+** (Terminal Access Controller Access-Control System Plus) es un protocolo para **autenticar y autorizar** usuarios que acceden a dispositivos de red, como routers y switches.

Cuando un WAP envía una solicitud de autenticación a un servidor TACACS+, esta incluye las credenciales del usuario y otra información de la sesión. El paquete completo suele **cifrarse** para:

- Proteger la confidencialidad e integridad de la solicitud.
- Evitar que un tercero que la intercepte vea información sensible.
- Impedir que la solicitud sea manipulada o sustituida por una maliciosa.

Se pueden usar métodos como **SSL/TLS** o **IPsec**, según la configuración del servidor TACACS+ y las capacidades del WAP.

---

## Ataque de desasociación

Un **ataque de desasociación** (*deauthentication / disassociation attack*) busca interrumpir la comunicación entre un WAP y sus clientes enviando **tramas de desasociación** a uno o más clientes.

El WAP usa estas tramas de forma legítima para desconectar a un cliente. Al recibir una, el cliente se desconecta y debe volver a conectarse para seguir usando la red.

- Puede lanzarse **desde dentro o fuera** de la red, según la ubicación del atacante y las medidas de seguridad.
- Su objetivo directo es provocar desconexiones e interrupciones del servicio.
- Sirve como **precursor de otros ataques**, como **MITM** (Man-in-the-Middle): al forzar la reconexión de los clientes, quedan expuestos a más ataques.

> [!warning] Matiz
> El material de origen lo presenta como un ataque aplicable a todas las redes inalámbricas. En la práctica, las redes que implementan **802.11w** (Protected Management Frames), obligatorio en WPA3, mitigan este ataque.

---

## Fortalecimiento de redes inalámbricas

Medidas que aumentan de forma notable la seguridad:

- Deshabilitar la difusión del SSID
- WPA
- Filtrado MAC
- Implementar EAP-TLS

### Deshabilitar la difusión

Cuando se difunde el SSID, este se incluye en las **tramas de baliza** (*beacon frames*) que el WAP transmite regularmente para anunciar la red. Al deshabilitar la difusión, la red deja de ser visible para dispositivos que no estén ya conectados, lo que dificulta descubrirla y conectarse.

### WPA

Proporciona cifrado y autenticación sólidos frente al acceso no autorizado y la interceptación de datos. Tiene dos versiones:

- **WPA-Personal:** para redes domésticas y de pequeñas empresas.
- **WPA-Enterprise:** para organizaciones grandes; usa un **servidor de autenticación centralizado** (p. ej., RADIUS o TACACS+) para verificar la identidad de los clientes.

### Filtrado MAC

Permite al WAP **aceptar o rechazar** conexiones según la dirección MAC del dispositivo. Configurándolo para aceptar solo direcciones aprobadas, se evita que dispositivos no autorizados se conecten.

> [!warning] Limitaciones
> Ocultar el SSID y el filtrado MAC son medidas de *seguridad por oscuridad*: el SSID sigue apareciendo en el tráfico de asociación (como se indicó antes) y las direcciones MAC pueden observarse y **suplantarse** (*MAC spoofing*). Deben usarse como complemento, nunca como única defensa.

### Implementar EAP-TLS

Protocolo de seguridad que autentica y cifra las comunicaciones inalámbricas mediante **certificados digitales** e **infraestructura de clave pública (PKI)**. Verifica la identidad de los clientes y establece conexiones seguras, protegiendo contra el acceso no autorizado y la interceptación de datos sensibles.

---

## Referencia rápida: WEP vs WPA

| Característica | WEP | WPA / WPA2 / WPA3 |
| --- | --- | --- |
| **Algoritmo** | RC4 | AES (entre otros) |
| **Clave** | 40 o 104 bits (+ IV de 24 bits) | 128 bits con AES |
| **Autenticación** | Clave compartida | PSK o servidor 802.1X |
| **Debilidad principal** | IV pequeño, fallo del CRC | Sin las debilidades de WEP |
| **Estado** | Obsoleto e inseguro | Recomendado (mínimo WPA2, mejor WPA3) |