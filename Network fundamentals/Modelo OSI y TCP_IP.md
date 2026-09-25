## Modelo OSI

**OSI (Open Systems Interconnection)** es un **modelo de referencia** utilizado para describir cómo se comunican los sistemas en una red.

Está compuesto por **7 capas**, cada una con funciones específicas y separadas.

> **Idea clave:** OSI sirve principalmente para **entender y analizar la comunicación de red por capas**.

---

## Modelo TCP/IP

**TCP/IP** es una **familia de protocolos de red** utilizada para la comunicación y transporte de datos en Internet y redes privadas.

No se limita a TCP e IP. También incluye protocolos como:

- **TCP** → transporte confiable de datos.
- **UDP** → transporte rápido sin conexión.
- **ICMP** → mensajes de control y diagnóstico.

> **Idea clave:** TCP/IP define los protocolos utilizados realmente para **comunicar y transportar datos en las redes**.

---

## OSI vs. TCP/IP

|OSI|TCP/IP|
|---|---|
|Modelo de referencia|Familia de protocolos|
|7 capas|Menos capas, agrupando funciones|
|Ayuda a analizar la comunicación por capas|Describe la comunicación utilizada en redes reales|
|Más conceptual y detallado|Más práctico|

Ambos son útiles para **entender y analizar conexiones de red**.

---

## Transferencia de paquetes

La comunicación ocurre **capa por capa** mediante una **PDU (Protocol Data Unit)**.

### Encapsulación

Cuando se envían datos:

1. La aplicación genera los datos.
2. Los datos pasan por las diferentes capas.
3. Cada capa agrega información, normalmente un **header (encabezado)**.
4. La PDU resultante pasa a la siguiente capa.
5. Finalmente, los datos se transmiten por la red.

Este proceso se llama **encapsulación**.

### Desencapsulación

En el receptor ocurre el proceso inverso:

1. Los datos llegan desde la red.
2. Cada capa procesa y elimina la información correspondiente.
3. Los datos pasan hacia las capas superiores.
4. Finalmente, la aplicación recibe los datos originales.

> **Encapsulación:** agregar información al pasar hacia abajo.  
> **Desencapsulación:** quitar/procesar información al pasar hacia arriba.

---

## Importancia para Pentesting

Los modelos **OSI y TCP/IP** ayudan a:

- Entender cómo se establece una conexión.
- Identificar en qué capa ocurre un problema.
- Analizar paquetes y tráfico de red.
- Comprender tráfico interceptado durante un pentest.
- Analizar una comunicación **capa por capa**.

> **OSI = modelo para entender la comunicación.**  
> **TCP/IP = familia de protocolos que permite la comunicación en redes.**

![[Pasted image 20260922122110.png]]