Un proxy es un dispositivo o servicio que se coloca entre dos puntos de una conexión y actúa como mediador del tráfico. Para ser considerado proxy, debe poder inspeccionar/intermediar el contenido del tráfico. Si solo reenvía tráfico sin actuar como mediador, técnicamente es un gateway.

### Conceptos clave

- **Seguridad:** HTTP Proxy (Burp Suite), SOCKS/SSH Proxy (Chisel, ptunnel, sshuttle).
- **Web:** Reverse proxies como Cloudflare o ModSecurity pueden filtrar tráfico malicioso.
- **Uso común:** Muchas personas confunden una **VPN** con un proxy porque ambas pueden cambiar la IP visible.
- **VPN ≠ Proxy:** Una VPN puede ocultar la IP y enrutar el tráfico, pero técnicamente no es necesariamente un proxy.
- Los proxies suelen operar en la **Capa 7 (Aplicación) del modelo OSI**.

### Tipos principales

1. **Forward / Dedicated Proxy**
    - Actúa en nombre del cliente.
    - El cliente se conecta al proxy y este realiza la petición al servidor.
2. **Reverse Proxy**
    - Actúa en nombre del servidor.
    - Recibe las peticiones de los clientes y las dirige hacia los servidores internos.
    - Ejemplos: Cloudflare, balanceadores y sistemas de protección web.
3. **Transparent Proxy**
    - Intercepta y reenvía tráfico sin requerir una configuración explícita del cliente.
    - Puede utilizarse para filtrado, control o monitoreo de tráfico.