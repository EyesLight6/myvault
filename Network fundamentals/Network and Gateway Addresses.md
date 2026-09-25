La dirección de red identifica a la red completa, no a un dispositivo específico.

Por ejemplo:

```
192.168.1.0/24
```

Aquí `192.168.1.0` representa la red.

> La dirección de red **no se asigna a un dispositivo**.

## Dirección de broadcast

La **dirección de broadcast** se utiliza para enviar información a **todos los dispositivos de una subred**.

En:

```
192.168.1.0/24
```

la dirección de broadcast es:

```
192.168.1.255
```

Por lo tanto:

```
192.168.1.0    → Dirección de red
192.168.1.1    → Host
192.168.1.2    → Host
...
192.168.1.254  → Host
192.168.1.255  → Broadcast
```

Por eso, en una subred `/24` hay **256 direcciones totales**, pero normalmente **254 son asignables a hosts**.

---

## Puerta de enlace (Default Gateway)

La **puerta de enlace predeterminada** es normalmente la dirección IP del **router** que permite a los dispositivos comunicarse con **otras redes**.

Por ejemplo:

```
PC
192.168.1.25
     │
     ▼
Router
192.168.1.1
     │
     ▼
Internet
```

Si tu PC quiere comunicarse con una dirección que **no pertenece a su propia red**, envía el tráfico al **default gateway**.

### Importante

Es común utilizar:

```
192.168.1.1
```

o:

```
192.168.1.254
```

como gateway, pero **no es obligatorio**. El administrador de la red puede utilizar cualquier dirección válida de host.

---

## 🧠 Resumen

|Dirección|Función|
|---|---|
|**Network Address**|Identifica la red|
|**Host Address**|Identifica un dispositivo|
|**Broadcast Address**|Envía a todos los dispositivos de la subred|
|**Default Gateway**|Router utilizado para llegar a otras redes|

> **Idea clave:**  
> **Red = identifica la red**  
> **Host = identifica el dispositivo**  
> **Broadcast = todos los dispositivos**  
> **Gateway = salida hacia otras redes**