El sistema binario utiliza únicamente dos valores:
```
0 y 1
```

Una dirección **IPv4 tiene 32 bits**, divididos en **4 octetos de 8 bits**.

---

## Valores de un octeto

Cada posición de los 8 bits tiene un valor:

```
128  64  32  16  8  4  2  1
```

Un `1` significa que ese valor **se suma** y un `0` significa que **no se suma**.

### Ejemplo: 192

```
128  64  32  16  8  4  2  1
 1   1   0   0  0  0  0  0
```

Entonces:

```
128 + 64 = 192
```

Por lo tanto:

```
11000000 = 192
```

---

## Ejemplo completo

IP:

```
192.168.10.39
```

En binario:

```
192       168       10        39
 ↓         ↓        ↓         ↓
11000000 . 10101000 . 00001010 . 00100111
```

Cada octeto siempre tiene **8 bits**.

---

## De binario a decimal

Simplemente sumamos los valores donde aparece un `1`.

Por ejemplo:

```
00101010
```

Tiene:

```
32 + 8 + 2 = 42
```

Por lo tanto:

```
00101010 = 42
```

---

## De decimal a binario

Para convertir decimal a binario, buscamos qué valores necesitamos sumar.

Ejemplo:

```
39
```

Buscamos:

```
32 + 4 + 2 + 1 = 39
```

Entonces colocamos `1` en esas posiciones:

```
128 64 32 16 8 4 2 1
 0   0  1  0 0 1 1 1
```

Resultado:

```
39 = 00100111
```

---

## Máscara de subred

Las máscaras también se representan en binario.

Ejemplo:

```
255.255.255.0
```

En binario:

```
11111111.11111111.11111111.00000000
```

Esto corresponde a:

```
/24
```

Porque hay **24 bits en** `**1**`.

### 🧠 Regla para recordar

```
IP IPv4:
32 bits → 4 octetos → 8 bits cada uno

Valores de un octeto:
128 64 32 16 8 4 2 1

1 → se suma
0 → no se suma
```

> **Idea clave:** Una IP que vemos como `192.168.10.39` es simplemente una forma más fácil de leer los mismos **32 bits binarios**.