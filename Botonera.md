# Botonera
este objeto es la encapsulacion de la botonera de la interfaz, ademas de todo el funcionamiento de la misma, este objeto posee la siguiente estructura:
```javaescript
Botonera(estructura): {
  Boton(tipo):{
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
como se puede observar en la estructura anterior el posee un objeto interno llamado **Boton** de los cuales exiten 3 tipos predeterminados con sus respectivos estilos para su uso que son:
* abrir
* nuevo
* guardar
* listar
* redactar
* modificar
* eliminar
de todos estos tipos es importante simpre colocar el tipo abrir que es la cara frontal de dicha botonera, si este boton la botonera no funcionara de forma correcta