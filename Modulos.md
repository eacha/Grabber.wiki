Security Grabber esta formado por varios módulos, que contienen las distintas pruebas para los protocolos.

## Modulos actuales
* [Database](https://github.com/eacha/Grabber/wiki/Database)
* [FTP](https://github.com/eacha/Grabber/wiki/FTP)
* [HTTP](https://github.com/eacha/Grabber/wiki/HTTP)
* [HTTPS](https://github.com/eacha/Grabber/wiki/HTTPS)
* [Input-Output](https://github.com/eacha/Grabber/wiki/Input---Output)
* [Mail](https://github.com/eacha/Grabber/wiki/Mail)
* [SSH](https://github.com/eacha/Grabber/wiki/SSH)
* [TLS](https://github.com/eacha/Grabber/wiki/TLS-Certificate)

## Descripción de los módulos
Cada modulo consta en varios protocolos que implementan los siguientes archivos:

### Data
Describe como va a ser almacenada la información en formato json, debe implementar las interfaces `CSVWritable, JsonWritable` y para cada variable debe contener implementar el correspondiente setter.

```java
public class NombreData implements CSVWritable, JsonWritable {
   .
   .
   .
@Override
    public String toJson() {
        Gson gson = new GsonBuilder().disableHtmlEscaping().create();
        return gson.toJson(this);
    }
}
```

### Protocolo
Este archivo define el comportamiento con respecto a cada protocolo, siempre contiene un timeout dependiendo del protocolo , socketFactory y un socket para establecer la conexión, un BufferReader y DataOutputStream para leer y escribir información por el socket y el método close para cerrar correctamente la conexión
```java
public class MySQL {
    private static final int TIMEOUT = 60000;
    private static SocketFactory socketFactory = SocketFactory.getDefault();

    private Socket socket;
    private BufferedReader in;

    public MySQL(String ip, int port) throws IOException {
        this.socket = socketFactory.createSocket(ip, port);
        this.in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
        socket.setSoTimeout(TIMEOUT);
    }

         .
         .
         .

    public void close() throws IOException {
        this.socket.close();
    }

```

### Thread de ejecución
Los distintos protocolos se corren en threads para obtener una mayor velocidad de ejecución, para realizar esto se debe implementar una clase que herede de Thread e implemente el método run esta función debe manejar todos los posibles errores.

Por convención esta clase contiene un log que permite registrar los distintos errores.

```java

public class <claseThread> extends  Thread{
    private static final Logger logger = Logger.getLogger(<claseThread>.class.getName());
    private static final int IP = 0;

    private FileReader reader;
    private FileWriter writer;
    private int port;

    public (<claseThread>(FileReader reader, FileWriter writer, int port, <otros-parametros> ) {
        this.reader = reader;
        this.writer = writer;
        this.port = port;
    }

    @Override
    public void run() {
        String[] columns;

        while((columns = this.reader.nextLine()) != null) {
            "Código para ejecutar el protocolo"
        }
    }
}
```


