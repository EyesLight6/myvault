---
tags:
  - criptografia
  - ciberseguridad
  - cifrado
  - aes
  - des
  - rsa
aliases:
  - Cifrado
  - Encryption
  - Cifrado simétrico y asimétrico
---

# Criptografía

> [!abstract] Resumen
> El cifrado protege los datos que viajan por Internet (pagos, correos, información personal) para que sean **confidenciales** y no puedan **manipularse**. Se basa en algoritmos matemáticos y **claves digitales** que transforman los datos en una forma ilegible para personas no autorizadas. Existen dos grandes familias: cifrado **simétrico** y **asimétrico**.

## Índice

- [[#Introducción]]
- [[#Cifrado simétrico]]
- [[#Cifrado asimétrico]]
- [[#Estándar de Cifrado de Datos (DES)]]
- [[#Estándar de Cifrado Avanzado (AES)]]
- [[#Modos de cifrado]]
- [[#Referencia rápida: simétrico vs asimétrico]]

---

## Introducción

Los datos se cifran mediante **algoritmos criptográficos** basados en operaciones matemáticas. La facilidad para descifrar un texto cifrado o una clave depende del método usado: con técnicas de última generación y claves largas, el cifrado es muy seguro y casi imposible de vulnerar por ahora.

En principio se distingue entre técnicas **simétricas** y **asimétricas**. Los métodos asimétricos solo existen desde hace unas pocas décadas, pero son los más utilizados en la comunicación digital.

---

## Cifrado simétrico

También llamado **cifrado de clave secreta** (*secret key encryption*). Usa **la misma clave** para cifrar y descifrar, por lo que emisor y receptor deben tener esa clave.

- Si la clave se **filtra o se pierde**, la seguridad de los datos deja de estar garantizada.
- Los puntos críticos son la **distribución**, el **almacenamiento** y el **intercambio** de las claves.
- Ejemplos de algoritmos: **AES** (Advanced Encryption Standard) y **DES** (Data Encryption Standard).
- Se usa a menudo para cifrar **grandes cantidades de datos**, como archivos en un disco o datos enviados por una red.
- **AES** se considera hoy el algoritmo de cifrado más seguro.

---

## Cifrado asimétrico

También llamado **cifrado de clave pública** (*public-key encryption*). Usa **dos claves** distintas:

- **Clave pública** (*public key*): sirve para **cifrar**.
- **Clave privada** (*private key*): sirve para **descifrar**.

Cualquiera puede usar la clave pública para cifrar datos dirigidos a alguien, pero **solo el destinatario** con la clave privada asociada puede descifrarlos. Ejemplos de métodos: **RSA** (Rivest–Shamir–Adleman), **PGP** (Pretty Good Privacy) y **ECC** (criptografía de curva elíptica).

**Aplicaciones habituales:**

| | | |
| --- | --- | --- |
| Firmas electrónicas | SSL/TLS | VPN |
| SSH | PKI | Nube |

### Ventajas

- **Seguridad:** se apoya en problemas matemáticos muy difíciles de resolver, por lo que no puede romperse con ataques simples.
- **Sin intercambio secreto de claves:** como la clave pública puede ser accesible para todos, se evita el problema típico del cifrado simétrico.
- **Autenticación:** permite usar **firmas digitales**.

---

## Estándar de Cifrado de Datos (DES)

**DES** es un **cifrado por bloques de clave simétrica** (*symmetric-key block cipher*): usa la misma clave para cifrar y descifrar.

- La clave tiene **64 bits**, pero **8 se usan como suma de verificación**, así que la longitud real es de solo **56 bits**. Por eso siempre se habla de DES como de 56 bits.
- Para evitar el **análisis de frecuencia** (*frequency analysis*), no se cifran letras sueltas: cada **bloque de 64 bits** de texto en claro se convierte en un bloque de 64 bits de texto cifrado.

### Triple DES (3DES)

**3DES** extiende DES para cifrar de forma más segura. Suele emplear **tres claves**: la primera cifra los datos, la segunda los descifra y la tercera los vuelve a cifrar. Se consideraba más seguro que DES por aplicar tres rondas, aunque sigue limitado por la clave de 56 bits.

**AES**, su sucesor, ofrece mayor seguridad con claves más largas y es hoy la tecnología de cifrado simétrico más utilizada.

> [!warning] Algoritmos y modos a evitar
> - **DES** ya no es seguro: su clave de 56 bits puede romperse por fuerza bruta en poco tiempo.
> - **3DES** también se considera **obsoleto** y está en retirada (su seguridad efectiva es inferior a lo que sugieren sus tres claves, y su bloque de 64 bits lo hace vulnerable en grandes volúmenes de datos).
> - El modo **ECB** de los cifrados por bloques no debe usarse (ver más abajo).

---

## Estándar de Cifrado Avanzado (AES)

**AES** usa claves de **128 bits** (AES-128), **192 bits** (AES-192) o **256 bits** (AES-256). Es **más rápido que DES** porque su estructura es más eficiente, lo que importa sobre todo al cifrar grandes cantidades de datos.

**Dónde se encuentra AES:**

| | | |
| --- | --- | --- |
| WLAN IEEE 802.11i | IPsec | SSH |
| VoIP | PGP | OpenSSL |

> [!bug] Correcciones respecto a la fuente
> - **DES** no es una combinación de *one-time pad*, permutación y sustitución. Es una **red de Feistel** con rondas de sustitución y permutación; el *one-time pad* es un concepto distinto.
> - **AES** trabaja siempre con **bloques de 128 bits**; lo que cambia entre AES-128, 192 y 256 es solo la longitud de la clave. Además, su velocidad se debe a su diseño y a la aceleración por hardware (AES-NI); la paralelización solo es posible en algunos modos (como CTR y GCM).
> - **CBC** no es el "modo predeterminado" de AES en general, y **TLS 1.3 lo eliminó** por ataques como los de *padding oracle*. Hoy se prefiere **GCM**.

---

## Modos de cifrado

Un **modo de cifrado** (*cipher mode*) define cómo un cifrado por bloques procesa y combina los bloques (normalmente de 64 o 128 bits) para cifrar un mensaje de cualquier longitud.

| Modo | Descripción y usos |
| --- | --- |
| **ECB** (Electronic Code Book) | No se recomienda por su susceptibilidad a ciertos ataques y porque **no oculta bien los patrones** de los datos: el análisis estadístico puede revelar partes del texto en claro, por ejemplo en aplicaciones web |
| **CBC** (Cipher Block Chaining) | Se usa para cifrar mensajes, como en el cifrado de disco y el correo electrónico. Presente en TrueCrypt, VeraCrypt, TLS y SSL |
| **CFB** (Cipher Feedback) | Adecuado para cifrar **flujos de datos en tiempo real**, como comunicaciones de red o archivos en tránsito. Aparece en PKCS y en BitLocker de Microsoft |
| **OFB** (Output Feedback) | También para **flujos de datos** y comunicaciones en tiempo real; se considera mejor por cómo se genera el flujo de claves (*key stream*). Se encuentra en PKCS y en SSH |
| **CTR** (Counter) | Cifra flujos en tiempo real con AES: comunicación de red, cifrado de disco y otros escenarios en tiempo real. Ejemplos: IPsec y BitLocker |
| **GCM** (Galois/Counter) | Protege **confidencialidad e integridad a la vez**. Se usa en comunicaciones inalámbricas, VPN y otros protocolos seguros |

Cada modo tiene características propias y es más adecuado para ciertos casos. La elección depende de los **requisitos de la aplicación** y de los **objetivos de seguridad**.

---

## Referencia rápida: simétrico vs asimétrico

| Característica | Simétrico | Asimétrico |
| --- | --- | --- |
| **Claves** | Una sola clave secreta compartida | Par de claves: pública y privada |
| **Uso de la clave** | La misma para cifrar y descifrar | Pública para cifrar, privada para descifrar |
| **Problema principal** | Distribución e intercambio seguro de la clave | Rendimiento más pesado |
| **Uso típico** | Grandes volúmenes de datos (discos, redes) | Intercambio de claves, firmas digitales, PKI |
| **Ejemplos** | AES, DES, 3DES | RSA, PGP, ECC |
