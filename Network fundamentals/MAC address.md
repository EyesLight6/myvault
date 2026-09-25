Una MAC (Media Access Control) es la dirección física de una interfaz de red. Cada dispositivo conectado a una red tiene una dirección MAC asociada a su tarjeta o adaptador de red.

Una MAC tiene:

- **48 bits**
- **6 bytes u octetos**
- Se representa normalmente en **hexadecimal**

Ejemplo:

```
DE:AD:BE:EF:13:37
```

También puede escribirse como:

```
DE-AD-BE-EF-13-37
DEAD.BEEF.1337
```

Las tres formas representan la misma dirección MAC.

### Ejemplo en hexadecimal y binario

Cada octeto representa **8 bits**:

```
DE : AD : BE : EF : 13 : 37
```

En binario:

```
11011110 : 10101101 : 10111110 : 11101111 : 00010011 : 00110111
```

Por lo tanto:

```
6 octetos × 8 bits = 48 bits
```

---

## ¿Dónde se utilizan las direcciones MAC?

La dirección MAC está relacionada con la interfaz física o de enlace utilizada por un dispositivo.

Algunos estándares mencionados son:

- **Ethernet → IEEE 802.3**
- **Bluetooth → IEEE 802.15**
- **WLAN/Wi-Fi → IEEE 802.11**

Cada interfaz de red tiene su propia dirección MAC. El fabricante normalmente establece esta dirección en el hardware, aunque puede modificarse temporalmente mediante software.

---

## MAC y comunicación en la red

La **IP** sirve para identificar y comunicar dispositivos a nivel de **capa 3**, mientras que la **MAC** se utiliza en la **capa 2** para realizar la entrega dentro de la red local.

Cuando se envía un paquete IP, la comunicación necesita una dirección MAC de destino para construir la trama de capa 2.

Si el destino está en la **misma subred**:

```
PC A → MAC del PC B
```

Si el destino está en **otra subred**:

```
PC A → MAC del router/gateway
```

Es decir, cuando queremos salir de nuestra red local, la trama Ethernet se dirige inicialmente a la MAC de la **puerta de enlace predeterminada**.

### Ejemplo

Supongamos:

```
PC A
IP: 192.168.1.10
MAC: AA:AA:AA:AA:AA:AA

PC B
IP: 192.168.1.20
MAC: BB:BB:BB:BB:BB:BB

Router
IP: 192.168.1.1
MAC: CC:CC:CC:CC:CC:CC
```

Si PC A quiere comunicarse con PC B:

```
PC A → MAC de PC B
```

Si PC A quiere comunicarse con una IP que está fuera de su red:

```
PC A → MAC del router
```

---
## Estructura de una dirección MAC
### Tipos de dirección MAC

El primer octeto de una MAC contiene bits especiales que permiten identificar determinadas características de la dirección.

Entre ellas están:

- **Unicast**
- **Multicast**
- **Global**
- **Localmente administrada**

---

## MAC Unicast

Una dirección **Unicast** identifica una comunicación dirigida a **un único host**.

El último bit del primer octeto permite identificar este tipo de dirección:

```
0 = Unicast
1 = Multicast
```

Por ejemplo:

```
DE:AD:BE:EF:13:37
```

El primer octeto es:

```
DE
```

En binario:

```
11011110
       ↑
       0 → Unicast
```

Por lo tanto, se trata de una dirección Unicast.

**Idea sencilla:**

```
Unicast = uno → uno
```

Un dispositivo envía los datos específicamente a un host.

---

## MAC Multicast

En **Multicast**, los datos pueden enviarse a un **grupo de dispositivos**.

No significa que todos los dispositivos de la red tengan que recibirlos y procesarlos; los hosts pertenecientes al grupo correspondiente pueden aceptar el tráfico.

El material muestra como ejemplo:

```
01:00:5E:EF:13:37
```

  

**Idea sencilla:**

```
Multicast = uno → varios
```

---

## MAC Broadcast

**Broadcast** significa enviar información a todos los dispositivos del dominio de difusión correspondiente.

La dirección MAC de broadcast es:

```
FF:FF:FF:FF:FF:FF
```

En binario:

```
11111111:11111111:11111111:
11111111:11111111:11111111
```

Se utiliza, por ejemplo, cuando un dispositivo todavía no conoce la dirección MAC del destinatario. El material menciona **ARP** y **DHCP** como ejemplos de protocolos que utilizan difusión.

**Idea sencilla:**

```
Broadcast = uno → todos
```

---

## MAC global y MAC local

Otro bit del primer octeto indica si la dirección corresponde a una dirección **global** o **administrada localmente**.

### OUI global

Indica una dirección asociada al esquema global definido por el IEEE.

### Administrada localmente

Indica que la dirección está administrada localmente en lugar de utilizar una asignación global del fabricante.

El material también muestra algunos rangos reservados para direcciones MAC locales:

```
02:00:00:00:00:00
06:00:00:00:00:00
0A:00:00:00:00:00
0E:00:00:00:00:00
```

  

---

## ARP: relacionar IP con MAC
### ARP Spoofing

ARP también puede ser utilizado en ataques porque un dispositivo puede enviar respuestas ARP falsas.

En un **ARP spoofing**, un atacante intenta asociar su propia dirección MAC con la IP de otro dispositivo, por ejemplo, la puerta de enlace.

Conceptualmente:

```
IP del router
      ↓
MAC real del router
```

se intenta hacer pasar como:

```
IP del router
      ↓
MAC del atacante
```

Si el engaño funciona, el tráfico destinado al router puede terminar pasando primero por el atacante, permitiendo realizar un ataque **Man-in-the-Middle (MITM)**.

Por esto, una MAC **no debe considerarse por sí sola un mecanismo suficiente de seguridad**, ya que puede ser modificada o suplantada.

---

## Ataques relacionados con MAC

El material menciona principalmente:

### MAC Spoofing

Consiste en **cambiar la MAC** de un dispositivo para hacerse pasar por otra interfaz.

```
MAC original
     ↓
MAC modificada
```

Puede utilizarse, por ejemplo, para intentar superar controles de acceso basados únicamente en MAC.

### MAC Flooding

Consiste en enviar una gran cantidad de direcciones MAC diferentes a un switch para intentar llenar su tabla de direcciones MAC y afectar su funcionamiento.

### Filtrado MAC

Algunas redes permiten el acceso únicamente a determinadas direcciones MAC. Si este mecanismo se utiliza como único control, puede intentarse evadir mediante suplantación de MAC.

---

# Resumen rápido

|Concepto|Significado|
|---|---|
|**MAC**|Dirección física/de enlace de una interfaz|
|**Tamaño**|48 bits = 6 bytes|
|**Formato**|Hexadecimal|
|**OUI**|Primeros 24 bits|
|**Parte individual**|Últimos 24 bits|
|**Unicast**|Uno → uno|
|**Multicast**|Uno → grupo|
|**Broadcast**|Uno → todos|
|**ARP**|Relaciona IP con MAC|
|**MAC Spoofing**|Suplantación de una MAC|
|**MAC Flooding**|Inundación de la tabla MAC|
|**Capa**|Capa 2 (enlace de datos)|

### Lo más importante para recordar

```
IP  → identifica lógicamente al dispositivo
MAC → identifica la interfaz en la red local
ARP → encuentra la MAC asociada a una IP
```

Y una MAC siempre tiene:

```
48 bits
= 6 bytes
= 6 grupos hexadecimales
```

Ejemplo:

```
DE:AD:BE:EF:13:37
```