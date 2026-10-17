---
tags:
  - ciberseguridad
  - web
  - sqli
  - union
  - pentesting
aliases:
  - SQL injection UNION attack
  - UNION based SQLi
  - Extracción de datos de otras tablas
---

# Ataques UNION (SQLi)

> [!abstract] Resumen
> Cuando una aplicación es vulnerable a inyección SQL y **muestra los resultados** de la consulta en su respuesta, la palabra clave `UNION` permite recuperar datos de **otras tablas** de la base de datos. Esto se conoce como **ataque UNION de inyección SQL**.

Véase también [[Inyección SQL]] para el resto de variantes de SQLi.

## Índice

- [[#Extracción de datos de otras tablas]]
- [[#Requisitos de UNION]]
- [[#Determinar el número de columnas]]
- [[#Sintaxis específica de cada base de datos]]
- [[#Encontrar columnas con un tipo de dato útil]]
- [[#Recuperar datos de interés]]
- [[#Recuperar varios valores en una sola columna]]

---

## Extracción de datos de otras tablas

`UNION` permite ejecutar una o más consultas `SELECT` adicionales y **añadir sus resultados** a los de la consulta original. Por ejemplo:

```sql
SELECT a, b FROM table1 UNION SELECT c, d FROM table2
```

Esta consulta devuelve un **único conjunto de resultados** con dos columnas, que combina los valores de `a` y `b` de `table1` con los de `c` y `d` de `table2`.

**Ejemplo de inyección.** Si la aplicación ejecuta esta consulta con la entrada `Gifts`:

```sql
SELECT name, description FROM products WHERE category = 'Gifts'
```

El atacante puede enviar la entrada:

```
' UNION SELECT username, password FROM users--
```

Lo que hace que la aplicación devuelva **todos los nombres de usuario y contraseñas**, junto con los nombres y descripciones de los productos.

---

## Requisitos de UNION

Para que una consulta `UNION` funcione deben cumplirse dos condiciones:

- Las consultas individuales deben devolver el **mismo número de columnas**.
- Los **tipos de datos** de cada columna deben ser **compatibles** entre ambas consultas.

Para llevar a cabo el ataque, normalmente hay que averiguar:

- Cuántas **columnas** devuelve la consulta original.
- Cuáles de esas columnas tienen un **tipo de dato adecuado** para alojar los resultados de la consulta inyectada.

---

## Determinar el número de columnas

Existen dos métodos habituales para averiguar cuántas columnas devuelve la consulta original.

### Método 1: `ORDER BY`

Se inyecta una serie de cláusulas `ORDER BY`, incrementando el índice de columna hasta que ocurra un error. Si el punto de inyección es una cadena entre comillas dentro de la cláusula `WHERE`:

```
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
```

El índice de una columna en `ORDER BY` puede indicarse por su posición, sin necesidad de conocer los nombres de las columnas. Cuando el índice supera el número real de columnas, la base de datos devuelve un error como:

```
The ORDER BY position number 3 is out of range of the number of items in the select list.
```

La aplicación puede mostrar ese error tal cual, devolver un error genérico o simplemente no mostrar resultados. En cualquier caso, basta con detectar **alguna diferencia** en la respuesta para deducir el número de columnas.

### Método 2: `UNION SELECT` con valores `NULL`

Se envía una serie de `UNION SELECT` con un número distinto de valores `NULL`:

```
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
```

Si el número de `NULL` no coincide con el de columnas, la base de datos devuelve un error como:

```
All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.
```

Se usa `NULL` porque los tipos de dato de cada columna deben ser compatibles entre la consulta original y la inyectada, y `NULL` es convertible a prácticamente cualquier tipo de dato común, lo que maximiza las probabilidades de éxito cuando el número de columnas es correcto.

Igual que con `ORDER BY`, la aplicación puede mostrar el error de la base de datos, un error genérico, o no devolver resultados. Cuando el número de `NULL` coincide con el de columnas, la base de datos añade una **fila adicional** al resultado, con valores nulos en cada columna. El efecto en la respuesta HTTP depende del código de la aplicación: en el mejor caso aparecerá contenido adicional, como una fila extra en una tabla HTML; en otros casos, los `NULL` pueden provocar un error distinto, como un `NullPointerException`.

> [!warning] Limitación del método de los NULL
> En el peor de los casos, la respuesta con el número incorrecto de `NULL` puede verse **igual** que la respuesta con el número correcto, lo que haría este método inútil. Conviene combinarlo con el método de `ORDER BY` si ocurre esto.

---

## Sintaxis específica de cada base de datos

En **Oracle**, toda consulta `SELECT` debe usar la palabra clave `FROM` y especificar una tabla válida. Para esto existe una tabla propia llamada `dual`, así que las consultas inyectadas en Oracle deben verse así:

```sql
' UNION SELECT NULL FROM DUAL--
```

Los ejemplos de este documento usan la secuencia de comentario de doble guion `--` para comentar el resto de la consulta original tras el punto de inyección. En **MySQL**, el doble guion debe ir seguido de un **espacio**; alternativamente puede usarse el carácter `#` como comentario.

> [!note] Más detalles
> Para la sintaxis específica de cada motor de base de datos (Oracle, MySQL, SQL Server, PostgreSQL, etc.), consulta el [SQL injection cheat sheet de PortSwigger](https://portswigger.net/web-security/sql-injection/cheat-sheet).

---

## Encontrar columnas con un tipo de dato útil

Un ataque UNION permite recuperar los resultados de una consulta inyectada. Los datos de interés suelen estar en forma de **cadena de texto**, así que es necesario encontrar una o más columnas cuyo tipo de dato sea, o sea compatible con, una cadena.

Tras determinar el número de columnas, se puede probar cada una colocando un valor de cadena por turno. Por ejemplo, si la consulta devuelve cuatro columnas:

```
' UNION SELECT 'a',NULL,NULL,NULL--
' UNION SELECT NULL,'a',NULL,NULL--
' UNION SELECT NULL,NULL,'a',NULL--
' UNION SELECT NULL,NULL,NULL,'a'--
```

Si el tipo de dato de la columna no es compatible con una cadena, la consulta inyectada provoca un error de base de datos, como:

```
Conversion failed when converting the varchar value 'a' to data type int.
```

Si no ocurre ningún error y la respuesta de la aplicación incluye contenido adicional con el valor de cadena inyectado, esa columna es adecuada para recuperar datos de tipo cadena.

---

## Recuperar datos de interés

Una vez determinados el número de columnas y cuáles admiten datos de cadena, se puede recuperar la información de interés.

**Supongamos que:**

- La consulta original devuelve **dos columnas**, ambas compatibles con cadenas.
- El punto de inyección es una cadena entre comillas dentro de la cláusula `WHERE`.
- La base de datos tiene una tabla `users` con las columnas `username` y `password`.

Se puede recuperar el contenido de la tabla `users` enviando:

```
' UNION SELECT username, password FROM users--
```

Para este ataque es necesario conocer que existe una tabla `users` con las columnas `username` y `password`. Sin esa información, habría que **adivinar** los nombres de tablas y columnas. Todas las bases de datos modernas ofrecen formas de examinar la estructura de la base de datos y determinar qué tablas y columnas contiene.

---

## Recuperar varios valores en una sola columna

En algunos casos, la consulta solo devuelve **una columna**. Es posible recuperar varios valores en esa única columna **concatenándolos**, incluyendo un separador que permita distinguirlos. Por ejemplo, en **Oracle**:

```sql
' UNION SELECT username || '~' || password FROM users--
```

Esto usa `||`, el **operador de concatenación de cadenas** en Oracle, para unir los valores de `username` y `password`, separados por el carácter `~`. El resultado contendría todos los usuarios y contraseñas, por ejemplo:

```
administrator~s3cure
wiener~peter
carlos~montoya
```

> [!note] Sintaxis según el motor
> Cada base de datos usa una sintaxis distinta para concatenar cadenas (por ejemplo, `CONCAT()` en MySQL, `+` en SQL Server). Consulta el [SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet) para los detalles de cada una.
