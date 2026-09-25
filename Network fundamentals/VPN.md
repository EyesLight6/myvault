Hay 3 tipos de VPN estas tienen un mismo objetivo de hacer que el usuario sienta que esta conectado a otra red completamente diferente


## VPN de sitio a sitio
El cliente como el servidor son dispositivos de red, normalmente son routers o firewalls estos comparten rangos de red completos. Se usa comunmente para unir redes de empresas a traves de internet, permitiendo varias ubicaciones se comuniquen por medio de internet como si fueran locales.

## VPN de acceso remoto 
Basicamente implica que el ordenador del cliente haga una interfaz virtual para que se comporte como si estuvieramos en la red de otro cliente. Un ejemplo de esto es HTB que usa openVPN que crea un TUN que nos permite acceder a los laboratorios.}

Si la VPN crea rutas para redes especificas (ej: 10.10.10.0/24) a esto se le llama Split-Tunnel VPN esto nos dice que la conexion hacia internet no sale de la VPN esto es lo ideal para los labs de HTB pero no para un empresa porque en algun caso que la maquina este infectada de algun malware no se podria hacer una deteccion basada en la red ya que esta no funcionaria ya que este trafica sale por internet 

## VPN SSL
Es una red privada virtual que permite conectar usuarios remotos de forma segura a los recursos internos de una empresa utilizando el cifrado SSL o TLS. Un ejemplo de estos son las pwnbox de HTB