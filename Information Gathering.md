
## Reconocimiento activo y pasivo 

Al momento que nosotros un reconocimiento a un objetivo ya sea para hacer pruebas de pentester y para obtener informacion existen dos 2 tipos el actrivo y el pasivo 

El activo es como interactuamos con la pagina por ejemplo haciendo uso de nmap podemos ver versiones de servicios, escaneos de puertos o trafico de red (corregir si no) al igual con curl de ver cabeceras y este tipo de informacion este es menos discreto pero garantiza que la informacion que saquemos este comprobada por nosotros

Por otro lado el pasivo es cuando no interactuamos directamente con ella es decir vemos perfiles de linkedin, facebook, buscamos empleados para ver su informacion o tambien usar herramientas web como lo seria wayback machine o ver codigo publico en paginas como github y ver si no hay credenciales o informacion dentro de estos reposistorios 

## WHOIS

Este es un protocolo de consulta y respuesta lo que whois es basicamente darle un nombre de dominio y este desplegara informacion relevante de este sitio objetivo la informacion que nos muestra puede ser la siguiente

- `Domain Name`: El propio nombre de dominio (p. ej., example.com)
- `Registrar`: La empresa donde se registró el dominio (p. ej., GoDaddy, Namecheap)
- `Registrant Contact`: La persona u organización que registró el dominio.
- `Administrative Contact`: La persona responsable de la gestión del dominio.
- `Technical Contact`: La persona que se ocupa de los problemas técnicos relacionados con el dominio.
- `Creation and Expiration Dates`: Cuándo se registró el dominio y cuándo está previsto que expire.
- `Name Servers`: Servidores que traducen el nombre de dominio a una dirección IP.

Aveces puede o no tener todas las cabeceras si no estan proporcionadas por el sitio, a nosotros como personas en desarrollo para pentesters lo que nos interesa es la informacion de contactos o perfiles que nos da ya que se podrian hacer campañas de phising o alguna ingeniera social para vulnerar esta parte, asi como tambien detalles tecnicos de servidores asi conocer su infrestructura, tambien podriamos acceder a whoisfreaks que basicamente es como un timeline para ver que tanto cambio la pagina y saber su evolucion}

## Enumeracion de subdominios

Normalmente siempre interactuamos con el dominio principal pero algunas paginas o aplicaciones web tienes subdominios ya se ocultos porque tiene informacion sensible o estan probando algo nuevo para implementarlo al dominio principal para enumerar subdominios existe la forma pasiva y activa 

La forma pasiva consiste en hacer un ataque de fuerza bruta con una wordlist empleando herramientas como lo seria ffuf esta forma alerta al servidor y es menos discreta sin embargo esta garantizado que podremos ver los subdominios que existen 

La forma pasiva es buscar en navegadores o en foros sin interactuar con el objetivo esta forma es mas discreta pero esta no garantiza que encontramos todos los subdominios que tenga la pagina objetivo

