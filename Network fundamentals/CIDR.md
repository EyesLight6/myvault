CIDR es una forma de indicar qué parte de una dirección IPv4 pertenece a la red y qué parte queda para los dispositivos (hosts).

Ya no depende de las antiguas clases A, B, C, D y E. En su lugar, se utiliza un número después de `/`, llamado **sufijo CIDR** o **prefijo**.

## Sufijo CIDR

El número después de `/` indica **cuántos bits pertenecen a la red**.

Por ejemplo:

`192.168.10.39/24`

El `/24` significa:

- **24 bits → red**
- **8 bits → hosts**
- IPv4 tiene **32 bits** en total.

### ¿De dónde sale el `/24`?

Tenemos esta máscara:

`255.255.255.0`

En binario:

`11111111.11111111.11111111.00000000`

Contamos los `1`:

**8 + 8 + 8 = 24**

Por eso:

`255.255.255.0` = `/24`

Y podemos escribir la dirección como:

`**192.168.10.39/24**`

### Idea clave

> **El número después de** `**/**` **nos dice cuántos bits de los 32 pertenecen a la red.**

Por ejemplo:

- `/24` → 24 bits de red, 8 de hosts
- `/16` → 16 bits de red, 16 de hosts
- `/8` → 8 bits de red, 24 de hosts