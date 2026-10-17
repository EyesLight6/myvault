---
tags:
  - criptografia
  - ciberseguridad
  - diffie-hellman
  - rsa
  - ecdh
  - ike
  - vpn
aliases:
  - Key Exchange
  - Intercambio de claves
---

# Mecanismos de Intercambio de Claves

> [!abstract] Resumen
> Los métodos de intercambio de claves permiten que dos partes intercambien **claves criptográficas de forma segura**. Son esenciales en muchos protocolos, porque la seguridad del cifrado depende del secreto de las claves. Cada método tiene características y fortalezas propias, y el apropiado depende de las circunstancias y requisitos de cada situación.

## Índice

- [[#Fundamentos]]
- [[#Diffie-Hellman]]
- [[#RSA]]
- [[#ECDH]]
- [[#ECDSA]]
- [[#Comparativa de algoritmos]]
- [[#Internet Key Exchange (IKE)]]

---

## Fundamentos

Estos métodos permiten que las dos partes acuerden una **clave secreta compartida** (*shared secret key*) a través de un **canal de comunicación inseguro**, y con ella cifran la comunicación entre ellas. Normalmente se logra mediante una operación matemática, como un cálculo basado en las propiedades de una función matemática o una serie de manipulaciones simples de la clave.

---

## Diffie-Hellman

El intercambio **Diffie-Hellman (DH)** permite a dos partes acordar una clave secreta compartida **sin comunicación previa ni información privada compartida**. Esa clave sirve para cifrar y descifrar los mensajes entre ellas. Se usa con frecuencia como base de canales seguros, como **TLS** (Transport Layer Security), que protege el tráfico web.

### Limitaciones

- **Vulnerable a ataques MITM** (Man-in-the-Middle). El atacante intercepta la comunicación y se hace pasar por una de las partes, generando una clave distinta con cada una y engañando a ambas para que la usen. Así puede leer y modificar los mensajes.
- **Rendimiento:** el DH clásico de campo finito es más pesado que el DH de curva elíptica (ECDH) a niveles de seguridad comparables, lo que puede afectar a dispositivos de baja potencia o sensibles a la latencia.

---

## RSA

**RSA** (Rivest–Shamir–Adleman) es un algoritmo de **clave pública** (*public-key*) muy utilizado. Se basa en las propiedades de los **números primos grandes**: es relativamente fácil multiplicarlos, pero muy difícil **factorizar** el resultado de vuelta en sus factores primos.

Se usa ampliamente en aplicaciones y protocolos que requieren comunicación segura y protección de datos, entre ellos:

- **Cifrar y firmar mensajes** para dar confidencialidad y autenticación.
- **Proteger datos en tránsito** en protocolos como **SSL** (Secure Socket Layer) y TLS.
- **Generar y verificar firmas digitales**, que dan autenticidad e integridad a documentos electrónicos y otros datos digitales.
- **Autenticar usuarios y dispositivos**, como en **PKINIT** (Public Key Cryptography for Initial Authentication in Kerberos), usado por Kerberos.
- **Proteger información sensible**, como datos personales y documentos confidenciales.

---

## ECDH

El **Diffie-Hellman de curva elíptica (ECDH)** es una variante de DH que usa **criptografía de curva elíptica** (*elliptic curve cryptography*, ECC) para generar la clave secreta compartida. Es más **eficiente** y **seguro** que el DH original, y se usa para:

- **Establecer canales seguros**, como en TLS.
- Ofrecer **confidencialidad directa perfecta** (*forward secrecy*): las comunicaciones pasadas no pueden revelarse aunque se comprometan las claves privadas. En la práctica esto requiere usar claves **efímeras** (variantes DHE/ECDHE).
- **Autenticar usuarios y dispositivos**, como en **IKE** (Internet Key Exchange), usado en las VPN.

---

## ECDSA

El **Algoritmo de firma digital de curva elíptica (ECDSA)** usa ECC para generar **firmas digitales** que autentican a las partes implicadas en el intercambio de claves.

---

## Comparativa de algoritmos

| Algoritmo | Acrónimo | Seguridad |
| --- | --- | --- |
| Diffie-Hellman | DH | Seguro con parámetros robustos y autenticación; más lento que ECDH con seguridad similar |
| Rivest–Shamir–Adleman | RSA | Ampliamente utilizado y seguro con tamaños de clave adecuados; computacionalmente más pesado que ECC a niveles de seguridad comparables |
| Elliptic Curve Diffie-Hellman | ECDH | Seguridad y velocidad mejoradas respecto al Diffie-Hellman tradicional |
| Elliptic Curve Digital Signature Algorithm | ECDSA | Seguridad y eficiencia mejoradas para la generación de firmas digitales |

---

## Internet Key Exchange (IKE)

**IKE** es un protocolo para establecer y mantener **sesiones de comunicación seguras**, como las de las VPN. Combina el intercambio **Diffie-Hellman** con otras técnicas criptográficas para intercambiar claves y negociar parámetros de seguridad. Es un componente clave de muchas soluciones VPN: permite el intercambio seguro de claves entre cliente y servidor y, con ello, establecer un **túnel cifrado**.

También sirve para autenticar usuarios y dispositivos, y suele combinarse con otros algoritmos: **RSA** para el intercambio de claves y las firmas digitales, y **AES** (Advanced Encryption Standard) para cifrar los datos.

IKE opera en **main mode** o en **aggressive mode**. El modo determina la secuencia y los parámetros del intercambio y afecta a la seguridad y el rendimiento de la sesión.

| Característica | Main mode (modo principal) | Aggressive mode (modo agresivo) |
| --- | --- | --- |
| **Uso** | Modo predeterminado | Modo alternativo |
| **Rendimiento** | Más lento | Más rápido: menos viajes de ida y vuelta y menos mensajes |
| **Intercambio** | Más flexible | Todos los parámetros de seguridad y claves se envían de una vez |
| **Protección de identidad** | Sí | **No** |
| **Seguridad** | Generalmente más seguro | Menos seguro |

> [!bug] Corrección respecto a la fuente
> El texto original dice que el main mode se realiza "en tres fases" y el aggressive mode "en dos". Es inexacto: **ambos modos pertenecen a la Fase 1** de IKE (establecer la asociación de seguridad), y la **Fase 2** (*quick mode*) negocia después los parámetros del tráfico. La diferencia real es el número de mensajes: el main mode usa **6 mensajes** (3 intercambios) y el aggressive mode solo **3 mensajes**.

### Claves precompartidas (PSK)

Una **Pre-Shared Key (PSK)** es un valor secreto compartido entre las dos partes del intercambio. Sirve para **autenticarlas** y establecer un secreto compartido que cifra la comunicación posterior.

- Su uso es **opcional** en IKE y depende de los requisitos de cada situación.
- Debe intercambiarse de forma segura **antes** de iniciar el intercambio de claves, por un canal **fuera de banda** (*out-of-band*) o entregando la clave físicamente.
- **Ventaja:** añade una capa de seguridad al permitir que las partes se autentiquen mutuamente.
- **Inconvenientes:** es difícil intercambiarla de forma segura y, si se compromete (por ejemplo, mediante un ataque MITM), la sesión IKE queda expuesta.

> [!warning] Aggressive mode con PSK
> Como el aggressive mode no protege la identidad, con una PSK el servidor devuelve un hash derivado de ella que un atacante puede **capturar y romper por fuerza bruta sin conexión** (*offline*). Por eso se recomienda evitarlo y, si es posible, usar autenticación por certificados.
