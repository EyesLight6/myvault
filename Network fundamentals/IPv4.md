Pv4 (Internet Protocol version 4) es un sistema utilizado para identificar dispositivos dentro de una red mediante direcciones IP.

### Formato

Una dirección IPv4 tiene:

- **32 bits**
- **4 bytes**
- Divididos en **4 octetos** de 8 bits.
- Cada octeto puede tener un valor de **0 a 255**.
- Se escribe en **notación decimal punteada**.

Ejemplo:

```
192.168.1.25
```

Cada número representa un octeto:

```
192 . 168 . 1 . 25
 ↑     ↑    ↑    ↑
 8b    8b   8b   8b
```

### Partes de una IP

Una dirección IP se divide conceptualmente en:

- **Network part:** identifica la **red**.
- **Host part:** identifica el **dispositivo dentro de esa red**.

Ejemplo conceptual:

```
192.168.1 . 25
└────────┘ └─┘
   Red     Host
```

La separación exacta depende de la **máscara de subred/prefijo**, no simplemente de los puntos.

### 🔢 Cantidad de direcciones

Al tener 32 bits:

```
2³² = 4,294,967,296
```

Por lo tanto, IPv4 permite aproximadamente **4.29 mil millones de valores de dirección**.

### ¿Quién asigna las IP?

- En una red local, un **router/servidor DHCP** puede asignar direcciones a los dispositivos.
- Los administradores pueden configurar IP manualmente.
- A nivel global, **IANA** coordina la asignación de bloques de direcciones IP a los registros regionales.

### Clases de IPv4

Históricamente las direcciones IPv4 se dividían en **clases A, B, C, D y E**, según el tamaño de las partes de red y host.

Actualmente este sistema de clases **ya no se utiliza para el direccionamiento normal**; fue reemplazado principalmente por **CIDR (Classless Inter-Domain Routing)**.

> 🧠 **Para recordar:**  
> `IPv4 = 32 bits = 4 octetos = 0–255 por octeto`