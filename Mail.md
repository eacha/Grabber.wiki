## SMTP
### Puertos
Puertos estudiados 25 y 465.
 
### Descripción
 Abre una conexión con el servidor, se obtiene el resultado del mensaje de bienvenida y de los comandos `HELP`, `EHLO`, se fuerza la conexión TLS `STARTTLS`, si esta es exitosa se realizan los test para una conexión cifrada con TLS.

### Versión segura 
Solo realiza los test para una conexión cifrada con TLS.

## POP3
### Puertos
Puertos estudiados 110 y 995.


### Descripción
Abre una conexión con el servidor, se obtiene el resultado del mensaje de bienvenida, se fuerza la conexión TLS `STARTTLS`, si esta es exitosa se realizan los test para una conexión cifrada con TLS.

### Versión segura 
Solo realiza los test para una conexión cifrada con TLS.

## IMAP
### Puertos
Puertos estudiados 143 y 993.


### Descripción
Abre una conexión con el servidor, se obtiene el resultado del mensaje de bienvenida, se fuerza la conexión TLS `STARTTLS`, si esta es exitosa se realizan los test para una conexión cifrada con TLS.

### Versión segura 
Solo realiza los test para una conexión cifrada con TLS.