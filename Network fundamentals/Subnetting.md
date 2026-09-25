El subnetting consiste en dividir una red IPv4 en varios rangos de direcciones más pequeños llamados subredes.

## ¿Para qué sirve?

Permite dividir una red grande en redes más pequeñas y determinar:

- **Dirección de red**
- **Dirección de broadcast**
- **Primer host**
- **Último host**
- **Número de hosts**

## Dividir una red

Para dividir una red en varias subredes se utilizan **potencias de 2**.

Por ejemplo, si necesitamos **4 subredes**:

`2² = 4`

Por lo tanto, debemos **agregar 2 bits a la máscara/CIDR**.

Ejemplo:

`192.168.12.128/26`

Queremos 4 subredes:

`/26 + 2 = /28`

La red original tiene:

`2⁶ = 64 direcciones`

Al dividirla entre 4:

`64 ÷ 4 = 16 direcciones por subred`

### Resultado

|Subred|Red|Broadcast|
|---|---|---|
|1|`.128`|`.143`|
|2|`.144`|`.159`|
|3|`.160`|`.175`|
|4|`.176`|`.191`|

  

### Idea clave

> **Para dividir una red en N subredes, buscamos una potencia de 2 que dé N, agregamos esos bits al CIDR y dividimos las direcciones en bloques iguales.**