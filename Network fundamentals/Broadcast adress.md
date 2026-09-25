La dirección de broadcast permite enviar un paquete a todos los dispositivos de una misma red al mismo tiempo.

Es como gritar un mensaje por un megáfono:

>  "¡Todos los dispositivos de esta red, escuchen!"

Todos los dispositivos reciben el mensaje, pero **no necesariamente tienen que responder**.

### Ejemplo

En una red:

```
192.168.1.0/24
```

La última dirección es:

```
192.168.1.255
```

Esta es la **dirección de broadcast**.

Si un dispositivo envía un paquete a:

```
192.168.1.255
```

el mensaje se dirige a **todos los dispositivos de la subred**:

```
          Broadcast
             │
      ┌──────┼──────┐
      ↓      ↓      ↓
    PC 1    PC 2   PC 3
```

### Importante

En una subred `/24`:

```
192.168.1.0   → Dirección de red
192.168.1.1   → Host
...
192.168.1.254 → Host
192.168.1.255 → Broadcast
```

Por eso, la dirección de broadcast es normalmente la **última dirección IPv4 de la subred**.

> **Idea clave:**  
> **Broadcast = enviar un mensaje a todos los dispositivos de la misma red.**