---
tags:
  - javascript
  - ofuscacion
  - ciberseguridad
  - ctf
  - codificacion
aliases:
  - JS Deobfuscation
  - Ofuscación JavaScript
  - Desofuscación
  - Codificación y Decodificación
---

# JavaScript Deobfuscation

> [!abstract] Resumen
> La **ofuscación** es una técnica usada del lado del cliente en JavaScript para dificultar la lectura del código. Se usa tanto para proteger código legítimo (evitar plagio, añadir una barrera de seguridad) como por atacantes, para que sus scripts maliciosos pasen desapercibidos ante analizadores automáticos de código. Esta nota cubre las técnicas de ofuscación más comunes, cómo desofuscar código y las codificaciones (Base64, Hex, ROT13) que suelen aparecer en estos ejercicios.

## Índice

- [[#¿Qué es la ofuscación?]]
- [[#Minificación de código]]
- [[#Empaquetado de código JS (packer)]]
- [[#Ofuscación avanzada]]
- [[#Desofuscación]]
- [[#Using what you learned in this section, try to deobfuscate 'secret.js' in order to get the content of the flag. What is the flag?]]
- [[#Análisis de la función generateSerial]]
- [[#cURL]]
- [[#Codificación y decodificación]]
- [[#Using what you learned in this section, determine the type of encoding used in the string you got at previous exercise, and decode it. To get the flag, you can send a 'POST' request to 'serial.php', and set the data as "serial=YOUR_DECODED_OUTPUT".]]
- [[#Skills Assessment]]

---

## ¿Qué es la ofuscación?

Es una técnica usada principalmente del lado del **cliente** en JavaScript que consiste en dificultar la lectura del código para las personas, convirtiendo un fragmento (o todo el código) en una especie de diccionario al que se hace referencia constantemente. Puede tener impacto en el rendimiento, pero para eso existen herramientas de ofuscación que evitan comprometerlo.

Dentro del ámbito del desarrollo, su uso principal es:

- Evitar el **plagio** de código.
- Servir como **barrera de seguridad** adicional en las páginas.

Sin embargo, su uso más extendido en el mundo real es en los **scripts de atacantes**, de modo que un analizador o autenticador de código automatizado lo deje pasar sin rechazarlo, cosa que sí podría ocurrir si el código no estuviera ofuscado.

---

## Minificación de código

Consiste básicamente en reducir el código a una sola línea, la cual en su gran mayoría termina siendo muy extensa. Suele aplicarse a código más grande, ya que en fragmentos de pocas líneas apenas se nota la diferencia.

---

## Empaquetado de código JS (packer)

Es un método de ofuscación fácil de reconocer por los **seis argumentos de función** que aparecen al inicio del código:

```javascript
function(p,a,c,k,e,d)
```

Esto convierte todo el código en una especie de diccionario basado en letras, y hace referencias usando esas mismas letras, de modo que el código conserve el mismo funcionamiento. Cada *packed* puede variar según el empaquetador usado, pero todos comparten cierto orden en la forma en que empaquetan el código.

Cumple su función de dificultar la lectura del código, pero es relativamente **sencillo** darse cuenta de cómo funciona, por lo que existen mejores opciones de ofuscación.

---

## Ofuscación avanzada

Existen métodos mucho más avanzados para ofuscar código y dificultar aún más su lectura, más allá del *packer* visto anteriormente. Hay sitios que ayudan a aplicar estas técnicas, moviendo valores y, por ejemplo, codificándolos en **Base64**, de modo que leer el código se vuelve mucho más complicado, al punto de no entender nada a simple vista.

---

## Desofuscación

Una vez visto cómo se ofusca el código, toca aprender el proceso para revertirlo.

### Embellecer

En ocasiones el código incluye técnicas de minificación. Para desofuscarlo correctamente, es importante antes dejarlo bien **ordenado** y en la forma en que normalmente estaría escrito. Existen herramientas web que cumplen esta función (*beautify*) de forma adecuada.

### Desofuscar

Una vez recuperada la estructura del código, se puede pasar a la desofuscación propiamente dicha. Para esto también existen herramientas en Internet que ayudan con el proceso. Algo a tener en cuenta es buscar un buen desofuscador para cada caso: si se usó un ofuscador personalizado, habría que aplicar **ingeniería inversa** para entender cómo desofuscar ese código específico.

---

## Using what you learned in this section, try to deobfuscate 'secret.js' in order to get the content of the flag. What is the flag?

Primero se observa que se hace referencia a un archivo llamado `secret.js`. Lo que hay que hacer es consultarlo con `curl`, junto con el host proporcionado:

```bash
curl -s "http://<IP>:<PORT>/secret.js"
```

Esto da como resultado el código ofuscado, así que se usa una herramienta *unpacker* para verlo correctamente:

![[unpacker.png]]

---

## Análisis de la función generateSerial

Una vez aplicado el *unpacker* al ejercicio anterior, se puede ver el código y que este define una función llamada `generateSerial()`.

Desglosando la función:

- Se define una variable `xhr` que crea un objeto **`XMLHttpRequest`**, básicamente un objeto que maneja peticiones web.
- Debajo se define una variable `url`, que construye una ruta dentro del mismo dominio hacia un archivo.
- Por último, `xhr.open` abre una petición HTTP de tipo **`POST`**.

---

## cURL

Ya se cubrió este tema en [[HTTP y cURL]] para profundizar en su uso.

#### Try applying what you learned in this section by sending a 'POST' request to '/serial.php'. What is the response you get?

Para este ejercicio basta con hacer la solicitud `POST`:

```bash
curl -X POST -s http://<IP>:<PORT>/serial.php
```

Esto devuelve una salida que corresponde a la flag.

---

## Codificación y decodificación

### Base64

Si se resolvió el ejercicio anterior, se puede notar que el resultado está codificado en **Base64**, reconocible por el uso de caracteres alfanuméricos y, en algunas ocasiones, uno o dos signos `==` al final como relleno (*padding*). La cadena codificada debe ser múltiplo de 4; si falta 1 o 2 caracteres para completarlo, se usa ese relleno.

Para decodificar una cadena en Base64 se puede usar `echo` junto con `base64`:

```bash
echo "N2gxNV8xNV9hX3MzY3IzN19tMzU1NGcz" | base64 -d
```

Esto devuelve el resultado decodificado. Para codificar algo, simplemente se omite la bandera `-d`.

### Hex

Es otra forma de codificación que usa **16 caracteres** (`a-f`, `0-9`). Este es el detalle clave para identificarla, y también cuenta con una tabla de valores que indica a qué equivale cada carácter (por ejemplo, `a` equivale a `61` en esta codificación).

Para codificar una cadena a hexadecimal:

```bash
echo "HOLA" | xxd -p
484f4c410a
```

Y para decodificarla:

```bash
echo "484f4c410a" | xxd -p -r
HOLA
```

### César / ROT13

Esta forma de codificación se basa en mover cada carácter **13 posiciones** hacia adelante en el alfabeto: por ejemplo, una `a` se convierte en `n`, una `b` en `o`, y así sucesivamente. Es relativamente más fácil de identificar. Para codificar o decodificar con `echo`:

```bash
echo "HOLA" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
UBYN
```

Para decodificar se aplica exactamente el mismo comando sobre la cadena codificada, ya que ROT13 es su propia inversa.

> [!note] Otras codificaciones
> Existen muchos más tipos de codificación, pero se pueden usar herramientas que identifiquen automáticamente de qué tipo se trata, para luego aplicar la herramienta de decodificación adecuada.

---

## Using what you learned in this section, determine the type of encoding used in the string you got at previous exercise, and decode it. To get the flag, you can send a 'POST' request to 'serial.php', and set the data as "serial=YOUR_DECODED_OUTPUT".

Con el resultado obtenido al decodificar la cadena, se obtiene un mensaje que se envía como dato en la petición `curl`, usando la bandera `-d`:

```bash
curl -s -X POST -d 'serial=Message' http://<IP>:<PORT>/serial.php
```

---

## Skills Assessment

### Try to study the HTML code of the webpage, and identify used JavaScript code within it. What is the name of the JavaScript file being used?

Se hace un `curl` para ver el HTML del sitio y revisarlo:

```bash
curl -s http://<IP>:<PORT>
```

Salida (fragmento relevante):

```html
...
   </style>
    <script src="api.min.js"></script>
</head>

<body>
    <div class="center">
        <h1>API Keys</h1>
        <p>API Keys control panel</p>
    </div>
</body>

</html>
```

El archivo JavaScript usado es `api.min.js`.

### Once you find the JavaScript code, try to run it to see if it does any interesting functions. Did you get something in return?

Se hace un `curl` añadiendo la ruta del archivo JS encontrado:

```bash
curl -s http://<IP>:<PORT>/api.min.js
```

Salida:

```javascript
eval(function (p, a, c, k, e, d) { e = function (c) { return c.toString(36) }; if (!''.replace(/^/, String)) { while (c--) { d[c.toString(a)] = k[c] || c.toString(a) } k = [function (e) { return d[e] }]; e = function () { return '\w+' }; c = 1 }; while (c--) { if (k[c]) { p = p.replace(new RegExp('\b' + e(c) + '\b', 'g'), k[c]) } } return p }('t 5(){6 7=\'1{n\'+\'8\'+\'9\'+\'a\'+\'b\'+\'c!\'+\'}\',0=d e(),2=\'/4\'+\'.g\';0[\'f\'](\'i\',2,!![]),0[\'k\'](l)}m[\'o\'](\'1{j\'+\'p\'+\'q\'+\'r\'+\'s\'+\'h\'+\'3}\');', 30, 30, 'xhr|HTB|_0x437f8b|k3y|keys|apiKeys|var|flag|3v3r_|run_0|bfu5c|473d_|c0d3|new|XMLHttpRequest|open|php|n_15_|POST||send|null|console||log|4v45c|r1p7_|3num3|r4710|function'.split('|'), 0, {}))
```

Al ejecutar este código, se obtiene la flag.

### As you may have noticed, the JavaScript code is obfuscated. Try applying the skills you learned in this module to deobfuscate the code, and retrieve the 'flag' variable.

Como el código está empaquetado (*packed*), se usa una herramienta de desofuscación. Resultado:

```javascript
function apiKeys(){
  var flag = 'HTB{flag!}',
      xhr = new XMLHttpRequest(),
      _0x437f8b = '/keys.php';
  xhr['open']('POST', _0x437f8b, true), xhr['send'](null)
}
console['log']('HTB{-----');
```

### Try to Analyze the deobfuscated JavaScript code, and understand its main functionality. Once you do, try to replicate what it's doing to get a secret key. What is the key?

Con el código ya desofuscado, se puede ver a qué archivo hace referencia (`/keys.php`) y con qué método responde (`POST`). Se replica con `curl`:

```bash
curl -s -X POST http://154.57.164.69:33060/keys.php
```

Salida:

```
4150495f70336e5f37333537316e365f31355f66756e
```

### Once you have the secret key, try to decide it's encoding method, and decode it. Then send a 'POST' request to the same previous page with the decoded key as "key=DECODED_KEY". What is the flag you got?

Por los caracteres de la cadena (solo `0-9` y `a-f`), se deduce que está codificada en **hexadecimal**. Al decodificarla se obtiene un mensaje, que se envía como dato en la petición `curl`:

```bash
curl -s -X POST -d "key=message!!" http://154.57.164.69:33060/keys.php
```
