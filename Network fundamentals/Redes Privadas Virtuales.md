---
tags:
  - redes
  - vpn
  - ipsec
  - pptp
  - ciberseguridad
aliases:
  - VPN
  - Virtual Private Network
---

# Redes Privadas Virtuales

> [!abstract] Resumen
> Una **Red Privada Virtual** (*Virtual Private Network*, VPN) es una tecnología que permite una conexión **segura y cifrada** entre una red privada y un dispositivo remoto. Gracias a ella, la máquina remota accede directamente a la red privada y a sus recursos y servicios de forma confidencial.

## Índice

- [[#Funcionamiento y usos]]
- [[#Componentes y requisitos]]
- [[#IPsec]]
- [[#PPTP]]
- [[#Referencia rápida: IPsec vs PPTP]]

---

## Funcionamiento y usos

Muchas empresas limitan el acceso a sus servidores internos, de modo que los clientes solo pueden alcanzarlos desde la red local. Aquí interviene la VPN.

**Ejemplo: administrador remoto.** Un administrador que debe gestionar los servidores internos desde otra ubicación:

1. Se conecta al **servidor VPN** a través de Internet.
2. Se **autentica** y se crea un **túnel cifrado**, de modo que nadie más pueda leer la transferencia de datos.
3. Su equipo recibe una **dirección IP local (interna)**, desde la cual puede acceder y gestionar los servidores internos.

### Puertos habituales

| Protocolo VPN | Puerto |
| --- | --- |
| PPTP (Point-to-Point Tunneling Protocol) | TCP/1723 |
| IKEv1 e IKEv2 | UDP/500 |

### Por qué se usan las VPN

- **Seguridad:** cifran la conexión entre el dispositivo remoto y la red privada, lo que dificulta que un atacante intercepte y robe información sensible.
- **Acceso remoto desde cualquier lugar:** los empleados acceden a recursos como servidores de correo y de archivos desde casa o mientras viajan, con solo tener conexión a Internet.
- **Costo:** suelen ser más rentables que las líneas arrendadas (*leased lines*) o las conexiones dedicadas (*dedicated connections*), porque usan la red pública de Internet.
- **Interconexión de sedes:** permiten unir varias ubicaciones remotas, como sucursales (*branch offices*), en una única red privada, lo que facilita la gestión y el acceso a los recursos.

---

## Componentes y requisitos

| Requisito | Descripción |
| --- | --- |
| **Cliente VPN** | Se instala en el dispositivo remoto y establece y mantiene la conexión con el servidor VPN. Por ejemplo, un cliente OpenVPN |
| **Servidor VPN** | Equipo o dispositivo de red que acepta las conexiones de los clientes y enruta el tráfico entre ellos y la red privada |
| **Cifrado** | Las conexiones se cifran con diversos algoritmos y protocolos, como AES e IPsec, para proteger la conexión y los datos |
| **Autenticación** | Cliente y servidor se autentican mutuamente mediante un secreto compartido (*shared secret*), un certificado u otro método |

A nivel TCP/IP, una conexión VPN suele usar **ESP** (*Encapsulating Security Payload*) para cifrar y autenticar el tráfico, lo que permite intercambiar datos de forma segura por la red pública de Internet.

---

## IPsec

**IPsec** (*Internet Protocol Security*) es un protocolo de seguridad de red, potente y muy utilizado, que proporciona **cifrado y autenticación** a las comunicaciones por Internet. Cifra la carga útil (*data payload*) de cada paquete IP y permite verificar su integridad y autenticidad.

Combina dos protocolos:

- **AH** (*Authentication Header*, Cabecera de autenticación): proporciona **integridad y autenticidad** a los paquetes IP, pero **no cifrado**. Añade una cabecera con una suma de comprobación criptográfica que permite verificar que el paquete no fue manipulado.
- **ESP** (*Encapsulating Security Payload*, Carga útil de seguridad encapsulada): proporciona **cifrado** y **autenticación opcional**. Cifra la carga útil de cada paquete IP y, opcionalmente, añade autenticación similar a la de AH.

### Modos de funcionamiento

| Modo | Descripción |
| --- | --- |
| **Transporte** | Cifra y autentica la carga útil de cada paquete IP, **pero no la cabecera IP**. Se usa para proteger la comunicación **extremo a extremo entre dos hosts** |
| **Túnel** | Cifra y autentica **todo el paquete IP**, incluida la cabecera. Se usa para crear un **túnel VPN entre dos redes** |

### Tráfico IPsec a través de un cortafuegos

Si hay un cortafuegos (*firewall*) entre el cliente VPN externo y el servidor VPN interno, debe permitir los siguientes protocolos:

| Protocolo | Puerto / Número | Descripción |
| --- | --- | --- |
| **IP** (Internet Protocol) | Protocolos IP **50 (ESP)** y **51 (AH)** | Protocolo base de la comunicación por Internet. En IPsec, los números 50 y 51 identifican las cabeceras VPN usadas entre cliente y servidor |
| **IKE** (Internet Key Exchange) | UDP/500 | Establece y mantiene la comunicación segura entre cliente y servidor. Se basa en **Diffie-Hellman** para negociar las claves secretas compartidas con las que se cifra y descifra el tráfico |
| **ESP** (Encapsulating Security Payload) | Protocolo IP 50 (NAT-T: UDP/4500) | Cifra el tráfico VPN usando las claves negociadas con IKE, ya sea directamente como protocolo IP 50 o encapsulado en UDP/4500 cuando hay **NAT traversal** |

Sin estos protocolos, el tráfico VPN sería vulnerable a la interceptación y manipulación.

> [!note] Aclaraciones sobre la fuente
> - Los valores `50` y `51` son **números de protocolo IP**, no puertos TCP/UDP: ESP y AH no usan puertos.
> - Para **PPTP**, además de TCP/1723 hay que permitir el protocolo **GRE (protocolo IP 47)**, que transporta los datos del túnel. El texto original no lo menciona.

---

## PPTP

El **Point-to-Point Tunneling Protocol (PPTP)** permite crear VPNs estableciendo un túnel entre el cliente y el servidor VPN y encapsulando los datos dentro de él. Es una extensión del **Protocolo Punto a Punto (PPP)** y es compatible con muchos sistemas operativos. Puede tunelizar protocolos como IP, IPX o NetBEUI sobre IP.

> [!warning] Protocolo obsoleto
> PPTP **ya no se considera seguro** por sus vulnerabilidades conocidas. Su método de autenticación, **MS-CHAPv2**, emplea el anticuado cifrado **DES**, que puede descifrarse fácilmente con hardware especializado. Desde 2012 su uso ha disminuido y ha sido sustituido en gran medida por **L2TP/IPsec**, **IPsec/IKEv2** y **OpenVPN**.

---

## Referencia rápida: IPsec vs PPTP

| Característica | IPsec | PPTP |
| --- | --- | --- |
| **Cifrado y autenticación** | ESP (cifrado) y AH (integridad) | Autenticación con MS-CHAPv2 (DES) |
| **Puertos / protocolos** | IKE UDP/500, ESP (IP 50), AH (IP 51), NAT-T UDP/4500 | TCP/1723 (más GRE, IP 47) |
| **Uso típico** | VPN entre redes o entre hosts | Acceso remoto heredado |
| **Estado** | Seguro y muy utilizado | Obsoleto e inseguro |
