Una máscara de subred (Subnet Mask) se utiliza para dividir una red en redes más pequeñas (subredes).

Tiene la misma longitud que una dirección IPv4:

- **32 bits**
- **4 octetos**

La máscara indica qué bits de la dirección IP corresponden a:

- **Parte de red:** bits que identifican la red.
- **Parte de host:** bits que identifican al dispositivo dentro de esa red.

### Ejemplo

```
IP:       192.168.1.25
Máscara:  255.255.255.0
```

Conceptualmente:

```
IP:       192.168.1 | 25
Máscara:  255.255.255 | 0
                    ↓
                 Host
```

En este caso:

```
192.168.1 → Red
25        → Host
```

### Regla básica

En una máscara:

```
255 → parte de RED
0   → parte de HOST
```

Aunque en la práctica la máscara puede tener valores intermedios y se representa frecuentemente mediante **CIDR**, por ejemplo:

```
192.168.1.25/24
```

El `/24` significa que **24 bits pertenecen a la parte de red** y los **8 restantes a la parte de host**.

> **Idea clave:** La IP identifica al dispositivo, mientras que la **máscara de subred nos indica qué parte de esa IP representa la red y qué parte representa al dispositivo**.