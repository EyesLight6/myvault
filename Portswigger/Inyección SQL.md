---
tags:
  - ciberseguridad
  - web
  - sqli
  - inyeccion
  - pentesting
aliases:
  - SQLi
  - SQL Injection
  - Inyección SQL (SQLi)
---

# Inyección SQL

> [!abstract] Resumen
> La **inyección SQL (SQLi)** es una vulnerabilidad de seguridad web que permite a un atacante **interferir con las consultas** que una aplicación realiza a su base de datos. Puede permitirle ver datos que normalmente no podría recuperar, e incluso modificarlos o eliminarlos.

## Índice

- [[#¿Qué es la inyección SQL?]]
- [[#Impacto de un ataque exitoso]]
- [[#Detección de vulnerabilidades]]
- [[#Inyección en distintas partes de la consulta]]
- [[#Ejemplos comunes]]
- [[#Ejemplo: recuperación de datos ocultos]]
- [[#Ejemplo: subvertir la lógica de la aplicación]]
- [[#Prevención]]

---

## ¿Qué es la inyección SQL?

Permite a un atacante ver datos que pertenecen a **otros usuarios** o cualquier dato al que la aplicación tenga acceso. En muchos casos también puede **modificarlos o eliminarlos**, provocando cambios persistentes en el contenido o el comportamiento de la aplicación.

En algunas situaciones, el ataque puede **escalarse** para comprometer el **servidor subyacente** u otra infraestructura *back-end*, y también puede usarse para realizar ataques de **denegación de servicio**.

---

## Impacto de un ataque exitoso

Un ataque exitoso puede dar acceso no autorizado a datos confidenciales, como:

- Contraseñas.
- Datos de tarjetas de crédito.
- Información personal de los usuarios.

La SQLi ha estado detrás de muchas **violaciones de datos de alto perfil**, con daños reputacionales y **multas regulatorias**. En algunos casos, el atacante consigue una **puerta trasera persistente** en los sistemas de la organización, lo que supone un compromiso a largo plazo que puede pasar desapercibido durante mucho tiempo.

---

## Detección de vulnerabilidades

Se puede detectar de forma manual aplicando un **conjunto sistemático de pruebas** contra cada punto de entrada de la aplicación:

| Prueba | Qué se busca |
| --- | --- |
| Comilla simple `'` | Errores u otras anomalías |
| Sintaxis SQL que evalúa el valor original del punto de entrada frente a un valor distinto | Diferencias sistemáticas en las respuestas de la aplicación |
| Condiciones booleanas como `OR 1=1` y `OR 1=2` | Diferencias entre las respuestas |
| *Payloads* diseñados para provocar **retrasos** al ejecutarse en la consulta | Diferencias en el tiempo de respuesta |
| *Payloads* **OAST** (*out-of-band*) que activan una interacción de red fuera de banda | Cualquier interacción resultante en el servidor que se monitorea |

También se pueden encontrar la mayoría de las vulnerabilidades de forma rápida y fiable con **Burp Scanner**.

---

## Inyección en distintas partes de la consulta

La mayoría de las vulnerabilidades aparecen en la cláusula `WHERE` de una consulta `SELECT`, un caso que los evaluadores experimentados conocen bien. Sin embargo, pueden darse en cualquier parte de la consulta y en distintos tipos de consultas:

- En sentencias `UPDATE`: dentro de los valores actualizados o de la cláusula `WHERE`.
- En sentencias `INSERT`: dentro de los valores insertados.
- En sentencias `SELECT`: dentro del nombre de la **tabla** o de la **columna**.
- En sentencias `SELECT`: dentro de la cláusula `ORDER BY`.

---

## Ejemplos comunes

- **Recuperación de datos ocultos:** modificar una consulta para que devuelva resultados adicionales.
- **Subversión de la lógica de la aplicación:** cambiar una consulta para interferir con la lógica de la aplicación.
- **Ataques `UNION`:** recuperar datos de otras tablas de la base de datos.
- **Inyección SQL ciega (*blind*):** los resultados de la consulta controlada no se devuelven en las respuestas de la aplicación.

---

## Ejemplo: recuperación de datos ocultos

Una tienda en línea muestra productos por categoría. Al elegir **Gifts**, el navegador solicita:

```
https://insecure-website.com/products?category=Gifts
```

La aplicación ejecuta esta consulta:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

| Fragmento | Significado |
| --- | --- |
| `*` | Todos los detalles |
| `FROM products` | Desde la tabla `products` |
| `category = 'Gifts'` | Donde la categoría es `Gifts` |
| `released = 1` | Y el producto está lanzado |

La restricción `released = 1` oculta los productos aún no lanzados (se puede suponer que estos tienen `released = 0`).

### Ataque 1: comentar el resto de la consulta

La aplicación no tiene defensas contra SQLi, así que un atacante puede solicitar:

```
https://insecure-website.com/products?category=Gifts'--
```

Lo que genera la consulta:

```sql
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```

`--` es un indicador de **comentario** en SQL: el resto de la consulta se ignora, eliminando `AND released = 1`. Resultado: se muestran **todos los productos de la categoría, incluidos los no lanzados**.

### Ataque 2: mostrar todas las categorías

```
https://insecure-website.com/products?category=Gifts'+OR+1=1--
```

Lo que genera:

```sql
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```

La consulta devuelve todos los elementos donde `category` es `Gifts` **o** `1=1`. Como `1=1` siempre es verdadero, se devuelven **todos los productos**, incluidas categorías que el atacante no conocía.

> [!note] Detalles de sintaxis
> En la URL, el `+` equivale a un espacio. En **MySQL**, el comentario `--` requiere un espacio después (`-- `); alternativamente se puede usar `#`.

> [!warning] Cuidado con `OR 1=1`
> Aunque parezca inofensivo en el contexto en que se inyecta, es común que una aplicación use los datos de una sola solicitud en **varias consultas**. Si tu condición llega a una sentencia `UPDATE` o `DELETE`, puede provocar una **pérdida accidental de datos**. Pruébalo solo en sistemas donde tengas **autorización**.

---

## Ejemplo: subvertir la lógica de la aplicación

Una aplicación permite iniciar sesión con usuario y contraseña. Si el usuario envía `wiener` y `bluecheese`, la aplicación verifica las credenciales con esta consulta:

```sql
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```

Si la consulta devuelve los datos de un usuario, el inicio de sesión es exitoso; si no, se rechaza.

Un atacante puede iniciar sesión **como cualquier usuario sin conocer su contraseña**, usando la secuencia de comentario `--` para eliminar la comprobación de la contraseña de la cláusula `WHERE`. Por ejemplo, enviando el usuario `administrator'--` y la contraseña en blanco, la consulta queda:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```

La consulta devuelve el usuario cuyo `username` es `administrator` y registra al atacante como ese usuario.

---

## Prevención

- Usar **consultas parametrizadas** (*prepared statements*), de modo que la entrada del usuario nunca se interprete como código SQL.
- **Validar y filtrar** la entrada como defensa adicional, no como única medida.
- Aplicar el **principio de mínimo privilegio** a la cuenta de base de datos que usa la aplicación.
- Evitar mostrar **errores detallados** de la base de datos al usuario.


