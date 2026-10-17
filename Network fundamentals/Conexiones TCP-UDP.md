---
tags:
  - redes
  - tcp
  - udp
  - ip
  - ciberseguridad
  - traceroute
aliases:
  - Conexiones TCP/UDP
  - Paquete IP
  - Encabezado IP
---

# Conexiones TCP/UDP

> [!abstract] Resumen
> **TCP** y **UDP** son los dos protocolos de transporte que se usan para transmitir información por Internet. TCP prioriza la **fiabilidad** (páginas web, correo) y UDP la **velocidad** (video, juegos en línea). Ambos viajan dentro de un **paquete IP**, cuyo encabezado contiene campos útiles tanto para el enrutamiento como para el análisis de red.

## Índice

- [[#TCP y UDP]]
- [[#Paquete IP]]
- [[#Carga útil de IP]]
- [[#TCP]]
- [[#UDP]]
- [[#Suplantación ciega]]

---

## TCP y UDP

Típicamente, las conexiones **TCP** transmiten datos importantes, como páginas web y correos electrónicos, mientras que las conexiones **UDP** transmiten datos en tiempo real, como video o juegos en línea.

**TCP** es un protocolo **orientado a la conexión** que asegura que todos los datos enviados de un equipo a otro sean recibidos. Es como una llamada telefónica: ambas partes permanecen conectadas hasta que termina. Si hay un error, el receptor lo notifica y el emisor **reenvía** los datos que faltan. Por eso es **fiable**, pero **más lento** que UDP: la transmisión y la recuperación de errores requieren más tiempo.

**UDP** es un protocolo **sin conexión**. Se usa cuando la **velocidad importa más que la fiabilidad**. No verifica que los datos lleguen completos y sin errores; si algo se pierde, el receptor no lo recupera ni se envía ningún mensaje para reenviarlo. Se pueden perder algunos datos, pero la transmisión general es más rápida.

| Característica | TCP | UDP |
| --- | --- | --- |
| **Conexión** | Orientado a conexión | Sin conexión |
| **Fiabilidad** | Garantiza la recepción y reenvía lo perdido | Sin verificación ni reenvío |
| **Velocidad** | Más lento | Más rápido |
| **Uso típico** | Páginas web, correo electrónico | Video en streaming, juegos en línea |

---

## Paquete IP

Un **paquete IP** es el área de datos que usa la **capa de red** del modelo **OSI** para transmitir datos entre equipos. Consta de un **encabezado** y la **carga útil** (*payload*), que son los datos reales.

**Analogía: una carta en un sobre.** El sobre es el encabezado: contiene remitente, destinatario e instrucciones de enrutamiento (por qué oficinas de correos debe pasar). La carta en sí es la carga útil.

### Encabezado IP

| Campo | Descripción |
| --- | --- |
| **Version** | Versión del protocolo IP en uso |
| **Internet Header Length** | Tamaño del encabezado en palabras de 32 bits |
| **Class of Service** | Importancia de la transmisión de los datos |
| **Total length** | Longitud total del paquete en bytes |
| **Identification (ID)** | Identifica los fragmentos del paquete cuando este se fragmenta |
| **Flags** | Indican la fragmentación |
| **Fragment Offset** | Posición del fragmento actual dentro del paquete |
| **Time to Live** | Cuánto tiempo puede permanecer el paquete en la red |
| **Protocol** | Protocolo usado para transmitir los datos, como TCP o UDP |
| **Checksum** | Detecta errores en el encabezado |
| **Source / Destination** | Origen y destino del paquete |
| **Options** | Información opcional para el enrutamiento |
| **Padding** | Rellena el paquete hasta completar una longitud de palabra |

### Campo IP ID

El **IP ID** es un campo de **16 bits** con un número único (0-65535) que identifica los fragmentos de un paquete. Sirve para detectar si un equipo tiene **varias direcciones IP en redes distintas**: sus paquetes salen con IDs distintos por paquete, pero **consecutivos** entre todas sus direcciones.

Ejemplo de tráfico visto con `tcpdump`:

```shell-session
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1337
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1338
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1339
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1340
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1341
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1342
```

Dos IP distintas envían paquetes a `10.129.1.1`, pero los IDs son **continuos** (1337 a 1342). Esto indica con fuerza que ambas direcciones pertenecen al **mismo host**.

### Campo Record-Route

El campo **Record-Route** del encabezado IP registra la **ruta** hacia el destino. Cuando este devuelve el *ICMP Echo Reply*, las direcciones IP de los dispositivos por los que pasó el paquete quedan listadas en el campo. Se activa con la opción `-R` de `ping`:

```bash
$ ping -c 1 -R 10.129.143.158

PING 10.129.143.158 (10.129.143.158) 56(124) bytes of data.
64 bytes from 10.129.143.158: icmp_seq=1 ttl=63 time=11.7 ms
RR:     10.10.14.38
        10.129.0.1
        10.129.143.158
        10.129.143.158
        10.10.14.1
        10.10.14.38

--- 10.129.143.158 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 11.688/11.688/11.688/0.000 ms
```

El campo contiene las direcciones de los dispositivos por los que pasó el paquete en su camino al destino y de vuelta:

| Trayecto | Direcciones registradas |
| --- | --- |
| Ida | `10.10.14.38` → `10.129.0.1` → `10.129.143.158` |
| Vuelta | `10.129.143.158` → `10.10.14.1` → `10.10.14.38` |

### Traceroute

Con `traceroute` se puede trazar la ruta con mayor precisión. Usando paquetes **TCP SYN**, el proceso es:

1. Se envía un paquete TCP SYN al destino con **TTL = 1**.
2. Un router que recibe un paquete con TTL mayor que 1 lo **decrementa** y lo reenvía al siguiente dispositivo.
3. Si llega con TTL = 1, el router lo **descarta** y devuelve un mensaje **ICMP Time Exceeded**.
4. Se anota la IP del router que envió ese mensaje.
5. Se envía otro TCP SYN aumentando el TTL en 1, y se repite.
6. Al llegar al destino se recibe un **TCP SYN/ACK** o un **TCP RST**, lo que indica que la ruta quedó trazada por completo.

> [!note] Aclaraciones sobre la fuente
> - **IP ID:** que los IDs sean consecutivos entre direcciones solo es una pista fiable si el sistema usa un contador global. Muchos sistemas modernos aleatorizan el ID por flujo, así que la técnica no siempre funciona.
> - **Record-Route:** la opción solo puede registrar **9 direcciones** como máximo y muchos routers la ignoran o la descartan, por lo que a menudo no devuelve la ruta completa.
> - **Traceroute:** por defecto, `traceroute` en Linux usa **UDP**; el modo TCP SYN se activa con `-T`. En Windows, `tracert` usa ICMP Echo.
> - **Puertos TCP:** identifican la **aplicación o servicio**, no la computadora (esta se identifica por su dirección IP).

---

## Carga útil de IP

La **carga útil** (*IP Data*) es la parte real del paquete. Contiene los datos de protocolos como **TCP** o **UDP**, igual que el contenido de la carta en el sobre.

---

## TCP

Los paquetes TCP, llamados **segmentos**, se dividen en **encabezado** y **carga útil**, y van **envueltos dentro del paquete IP**.

| Campo del encabezado | Función |
| --- | --- |
| **Puerto de origen** | Indica el puerto desde el que se envió el paquete |
| **Puerto de destino** | Indica el puerto al que se envía |
| **Número de secuencia** | Orden en que se enviaron los datos |
| **Número de confirmación** | Confirma que todos los datos se recibieron correctamente |
| **Flags de control** | Indican si el paquete marca el final de un mensaje, si es un acuse de recibo o si solicita repetir datos |
| **Tamaño de la ventana** | Cuántos datos puede recibir el receptor |
| **Checksum** | Detecta errores en el encabezado y la carga útil |
| **Puntero de urgencia** | Alerta al receptor de que hay datos importantes en la carga útil |

La **carga útil** contiene los datos que se transmiten, como el contenido de una conversación entre dos personas.

---

## UDP

UDP transfiere **datagramas** (pequeños paquetes de datos) entre dos hosts. Al ser **sin conexión**, no necesita establecer una conexión previa: los datos se envían directamente al host de destino.

Con `traceroute` sobre UDP, cuando el datagrama llega al destino se recibe un mensaje **Destination Unreachable / Port Unreachable**. Normalmente, `traceroute` usa paquetes UDP en hosts **Unix**.

---

## Suplantación ciega

La **suplantación ciega** (*blind spoofing*) es un ataque de manipulación de datos en el que el atacante envía información falsa por la red **sin ver las respuestas reales** del destino. Implica manipular los campos del encabezado IP para indicar direcciones de origen y destino falsas.

**Ejemplo:** se envía un paquete TCP al host de destino con puertos de origen y destino falsos y un **Número de Secuencia Inicial (ISN)** falso.

- El **ISN** es un campo del encabezado TCP que indica el número de secuencia del primer paquete de una conexión.
- Lo establece el emisor y lo envía al receptor en el primer paquete.

Se usa habitualmente para **romper la integridad de las conexiones** o **cortarlas** entre dispositivos, y también para **monitorizar** o **interceptar** tráfico.

> [!warning] Requisito y mitigación
> Para que el ataque funcione, el atacante necesita **adivinar el ISN** esperado por el destino. Los sistemas modernos generan ISN **aleatorios**, lo que hace mucho más difícil este ataque en la práctica. Además, el atacante no recibe las respuestas, por lo que solo sirve cuando basta con enviar paquetes sin ver la contestación.
