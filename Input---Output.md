## Input
Módulos que permiten leer la información en distintos formatos
### CSV 
Permite leer el input el formato CSV de manera concurrente, evitando deadlocks y hambruna.
### Nuevos Formatos
Para agregar nuevos formatos simplemente, se debe implementar la interfaz `FileReader` 

## Output
Módulos que permiten escribir la información en distintos formatos.

### CSV
Permite escribir el output el formato CSV de manera concurrente.
### Json
Permite escribir el output el formato Json de manera concurrente.
### Nuevos formatos
Para agregar nuevos formatos, se debe implementar la interfaz `FileWritter`, y inscribirla en el archivo `FileWritterFactory`. Además hay que crear la interfaz que implemente `Writable`, y los objetos que deseamos que puedan formatearse de esta nueva forma deben implementar esta nueva interfaz



