---
tags:
  - redes
  - autenticacion
  - ciberseguridad
  - kerberos
  - eap
  - pki
aliases:
  - Authentication Protocols
  - Autenticación en redes
---

# Protocolos de Autenticación

> [!abstract] Resumen
> Los protocolos de autenticación verifican la **identidad** de dispositivos, usuarios y otras entidades de una red de forma segura y estandarizada. También permiten intercambiar información de manera segura, lo que protege la **confidencialidad** e **integridad** de los datos sensibles y previene el acceso no autorizado. Sin ellos, identificar entidades de forma fiable sería difícil y a un atacante le resultaría más fácil comprometer la red.

## Índice

- [[#Clasificación de protocolos]]
- [[#LEAP vs PEAP]]
- [[#SSH y HTTPS]]

---

## Clasificación de protocolos

Agrupé los protocolos más utilizados por función para facilitar la consulta.

### Autenticación en red y dominio

| Protocolo | Descripción |
| --- | --- |
| **Kerberos** | Basado en un **Centro de Distribución de Claves** (*Key Distribution Center*, KDC). Usa **tiquetes** en entornos de dominio |
| **SRP** | Protocolo basado en contraseña que usa criptografía para proteger contra la intercepción (*eavesdropping*) y los ataques MITM |
| **PAP** | Protocolo simple que envía la contraseña del usuario en **texto plano** (*clear text*) por la red |
| **CHAP** | Verifica la identidad del usuario mediante un **three-way handshake** |

### Marco EAP y autenticación inalámbrica

| Protocolo | Descripción |
| --- | --- |
| **EAP** | *Framework* que da soporte a múltiples métodos de autenticación, lo que permite usar diversas tecnologías para verificar la identidad |
| **LEAP** | Protocolo inalámbrico desarrollado por Cisco. Usa EAP para la **autenticación mutua** entre cliente inalámbrico y servidor, y **RC4** para cifrar. Es vulnerable a ataques de diccionario y otras debilidades, y ha sido reemplazado en gran medida por EAP-TLS y PEAP |
| **PEAP** | Protocolo de **túnel seguro** para redes inalámbricas y cableadas. Se basa en EAP y usa **TLS** para cifrar la comunicación. Autentica al servidor con un **certificado** y puede autenticar al cliente con contraseñas, certificados o datos biométricos. Muy usado en redes empresariales |

### Identidad federada y SSO

| Protocolo | Descripción |
| --- | --- |
| **OAuth** | Estándar abierto de **autorización**: permite a los usuarios dar a terceros acceso a sus recursos web sin compartir sus contraseñas |
| **OpenID** | Protocolo de autenticación **descentralizado**: una única identidad para iniciar sesión en varios sitios web |
| **SAML** | *Security Assertion Markup Language*. Estándar basado en **XML** para intercambiar de forma segura datos de autenticación y autorización entre partes |
| **SSO** | *Single Sign-On*. Un único conjunto de credenciales para acceder a varias aplicaciones |

### Factores de autenticación

| Protocolo | Descripción |
| --- | --- |
| **2FA** | Combina **dos factores** distintos para verificar la identidad |
| **MFA** | Usa **múltiples factores**: algo que el usuario **sabe** (contraseña), algo que **tiene** (teléfono) o algo que **es** (biometría) |
| **FIDO** | *Fast IDentity Online*. Consorcio de empresas que desarrolla estándares abiertos para la **autenticación fuerte** |

### Canales seguros y PKI

| Protocolo | Descripción |
| --- | --- |
| **SSL** | Protocolo criptográfico para la comunicación segura en una red informática |
| **TLS** | Protocolo criptográfico que da seguridad a las comunicaciones por Internet. **Sucesor de SSL** |
| **HTTPS** | Versión segura de HTTP. Usa SSL/TLS para cifrar la comunicación y autenticar, de modo que terceros no puedan interceptar ni leer los datos. Muy usado en la navegación web |
| **SSH** | Protocolo para la comunicación segura entre cliente y servidor: acceso remoto por línea de comandos, ejecución remota de comandos y transferencia segura de archivos. Cifra para proteger contra la intercepción y también sirve para autenticar |
| **PKI** | Sistema para intercambiar información de forma segura basado en **claves públicas y privadas**, para el cifrado y las firmas digitales |

---

## LEAP vs PEAP

LEAP y PEAP pueden usarse para autenticar clientes inalámbricos al acceder a la red WiFi, o a empleados remotos que se conectan por VPN. En estos casos, SSH o HTTPS serían difíciles de implementar porque están diseñados para otros fines.

| Característica | LEAP | PEAP |
| --- | --- | --- |
| **Base** | EAP | EAP |
| **Cifrado** | RC4 (más débil) | Túnel **TLS**, con los algoritmos de cifrado de TLS (por ejemplo, AES) |
| **Autenticación del servidor** | Autenticación mutua con EAP | **Certificado** de clave pública del lado del servidor |
| **Hash MSCHAPv2** | No lo cifra | Lo cifra dentro del túnel |
| **Seguridad** | Más débil | Generalmente más seguro |
| **Estado** | Reemplazado en gran medida por EAP-TLS | Reemplazado en gran medida por EAP-TLS |

Ambos protocolos siguen siendo vulnerables a ataques específicos, y por eso se recomienda **EAP-TLS**.

> [!warning] Vulnerabilidades relevantes
> **LEAP** puede romperse por **ataques de diccionario sin conexión** sobre el intercambio de autenticación capturado, por lo que se considera inseguro. **PEAP** con MSCHAPv2 es más robusto, pero es atacable si el cliente **no valida el certificado del servidor** (por ejemplo, con un punto de acceso falso o *evil twin*). **EAP-TLS**, que usa certificados en ambos extremos, evita ambos problemas.

---

## SSH y HTTPS

En conexiones cableadas, protocolos como **SSH** y **HTTPS** se usan por defecto. Ambos:

- Usan **algoritmos de cifrado robustos** para proteger la información de autenticación entre cliente y servidor, lo que evita su intercepción o manipulación.
- Admiten **certificados digitales** y **PKI** para que el cliente **verifique la identidad del servidor**, lo que ayuda a prevenir ataques **MITM**.
- Tienen **amplio soporte** en distintos sistemas operativos y dispositivos, lo que facilita su despliegue.

> [!bug] Corrección respecto a la fuente
> El texto original dice que SSH y HTTPS usan "protocolos con SSL o TLS". Solo es cierto para **HTTPS**. **SSH no usa SSL/TLS**: tiene su propio protocolo de transporte y cifrado, y verifica al servidor mediante **claves de host** en lugar de certificados PKI (aunque admite certificados SSH opcionalmente).
