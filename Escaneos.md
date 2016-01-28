Se realizan escaneos semanales de las vulnerabilidades.

## Cronograma de escaneo
### Lunes
* HTTP (port 80)
* HTTPS (port 443)
* HTTP (port 8000)
* HTTP (port 8080)
* Certificates (port 443)

### Martes
* SMTP (port 25)
* SMTPS (port 465)
* POP3 (port 110)
* POP3 (port 995)
* IMAP (port 143)
* IMAPS (port 993)

### Miércoles
* VNC Server (port 5500)
* VNC Server (port 5900)
* VNC OVER HTTP (port 5800)
* NNTP (port 119)
* BGP (port 179)
* WHOIS (port 43/TCP)
* WHOIS (port 43/UDP)
* DNS (port 53/UDP)
* NTP (port 123/UDP)
* RIP (port 520/UDP)

### Jueves
* MyDoom (port 1080)
* MyDoom (port 3127)
* Bagle.H (port 2745)
* Blaster (port 4444)
* Sasser (port 5554)
* Bagle.B (port 8866)
* Dabber (port 9898)
* Spybot (port 9988)
* NetBus (port 12345)
* Sub7 (port 27374)
* Back Orifice (port 31337)
* Atlas Ripe Botnet (port 6667)
* Atlas Ripe Botnet (port 7000)

### Viernes
* FTP (port 21)
* SSH (port 22)
* CUPS (port 631)
* MySQL (port 3306)
* PostgreSQL (port 5432)
* MongoDB (port 27018)
* Microsoft SQL (port 1433)
* Telnet (port 23)

### Sábado (libre)
### Domingo (libre)

## Agregar un nuevo escaneo
Todos los escaneos deben ser ejecutados en modo root, para lo cual se crearon varios crontab que se ejecutan modo root para evitar realizar un cambio de privilegios inseguro.

### Crontab
Los scripts están desarrollados en Bash, se encuentran en la carpeta /usr/bin/local. Los datos obtenidos son almacenados en la carpeta /home/<eacha>/escaneos/<fecha-del-escaneo>, necesitan del archivo `chilean_ipv4.csv` que contiene las ips asociadas a Chile según ripe.

### ZMap
Para escanear si los equipos chilenos mantienen un puerto especifico abierto se utiliza ZMap de la siguiente manera:
```sh
usr/sbin/zmap -i ens192 -B 20M -p <port> -w ../../chilean_ipv4.csv -o <output-file>.csv &> <log-file>.log
```

### Security Grabber
Para realizar una segunda revisión a los equipos, se utiliza el programa Security Grabber, se debe ejecutar siempre después de la correspondiente ejecución de ZMap para obtener datos mas fiables:
```sh
/usr/bin/java -Xmx3g -jar /usr/local/bin/Grabber.jar --port=<port> --input=<zmap-output-file>.csv 
--output=<output-file>.json --module=<module-to-test> --outputModule=JSON --threads=2000 &> <log-file>.log
```