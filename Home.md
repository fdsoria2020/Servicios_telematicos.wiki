# Welcome to the Servicios_telematicos wiki!
## Clase 9 Febrero

para leer un fichero en lectura escritura open("","r+"), escritura "w"


## Clase 16 Febrero

Hablando del codigo servidor-http-simple.py:


Los protocolos de comunicaciones son:
APP: HTTP/HTML
Transporte: TCP/UDP
Red: IP
Enlace: Ethernet/WIFI
Fisico

en sockets para cambiar el tipo de ip mySocket = socket.socket(**socket.AF_INET**, socket.SOCK_STREAM)
para cambiar de entre udp y tcp mySocket = socket.socket(socket.AF_INET, **socket.SOCK_STREAM**) y se cambia a 

El numero maximo de puertos viene en la cabecera del protocolo de transporte 2¹⁶. Los primeros 1024 puertos estan reservados, el 80 vale para HTTP por ejemplo

Hablando de HTML:

siempre hay una marca de <html> de inicio y final. Entre <body> y <html> suele aparecer header. En el body se incluye  