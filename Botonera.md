# Botonera
este objeto es la encapsulacion de la botonera de la interfaz, ademas de todo el funcionamiento de la misma, este objeto posee la siguiente estructura:
```javaescript
Botonera(estructura): {
  boton(tipo):{
    tipo: string,
    nodo: DOM,
    estado: string,

    metodos
      construirNodo()
  }
  estructura: array,
  estado: string,
  nodo: DOM,
  botones: array,

    construir()
    inicializarBotones()
    agregarBotones(botones)
    agregarBoton(tipo)
    agregarEfectos()
    buscarBoton(tipo)
    listarBotones()
    quitarBoton(tipo)
    getEstado()
}
```
como se puede observar en la estructura anterior el posee un objeto interno llamado boton