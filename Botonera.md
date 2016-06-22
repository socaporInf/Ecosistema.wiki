# Botonera
este objeto es la encapsulacion de la botonera de la interfaz, ademas de todo el funcionamiento de la misma, este objeto posee la siguiente estructura:
```javascript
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
como se puede observar en la estructura anterior el posee un objeto interno llamado **Boton** de los cuales existen varios tipos predeterminados con sus respectivos estilos para su uso que son:

* abrir
* nuevo
* guardar
* listar
* redactar
* modificar
* eliminar

de todos estos tipos es importante simpre colocar el tipo abrir que es la cara frontal de dicha botonera, si este boton la botonera no funcionara de forma correcta.
## Indice
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#atributos) 
* [estructura](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#estructura)
* [estado](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#estado)
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#nodo)
* [botones](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#botones)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#metodos)
* [construir()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#construir)
* [inicializarBotones()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#inicializarbotones)
* [agregarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarbotonesbotones)
* [agregarBoton(tipo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarbotontipo)
* [agregarEfectos()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarefectos)
* [buscarBoton(tipo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#buscarbotontipo)
* [listarBotones()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#listarbotones)
* [quitarBoton(tipo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#quitarbotontipo)
* [getEstado()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#getestado)

## Atributos:
### estructura
Este atributo de tipo *Array* guarda la estructura que le fue pasada al objeto creador como parametro como por ejemplo:
```javascript
estructura = ['abrir','nuevo','buscar'];
```
### estado
Atributo de tipo *String* con el estado actual de la botonera;
# nodo
nodo DOM de la botonera
### botones
Arreglo de los objetos **Boton** agregados a la botonera
## Métodos
### construir()
Método que es invocado en la creacion del objeto, que se encarga de armar la estructura tanto lógica como física de dicha botonera
### inicializarBotones()
Agrega todos los botones que se encuentran en el arreglo *estructura* del objeto, se aconseja no utilizarlo luego de la creación del objeto, y si se quieren agregar botones usar la función [agregarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarBotonesbotones)
### agregarBotones(botones)
Recibe un arreglo con los tipos de los botones a agregar y dichos botones serán agregados a la interfaz, si la botonera se encuentra activa dichos botones aparecerán en la interfaz uno por uno con su propia transición. Ejemplo:
```javascript
botonera.agregarBotones(['redacta','guarda']);
``` 
### agregarBoton(tipo)
Agrega un **Boton** del tipo especificado a la botonera si dicha botonera esta activa el **Boton** aparecera con su transición. Ejemplo:
```javascript
botonera.agregarBoton('guardar');
```  
### agregarEfectos()
funcion que agrega el funcionamiento a la botonera
### buscarBoton(tipo)
Busca y retorna un **Boton** del tipo especificado. ejemplo
```javascript
var botonNuevo = botonera.buscarBoton('nuevo');
``` 
### listarBotones()
Muestra por consola una lista con los botones agregados
### quitarBoton(tipo)
Elimina el **Boton** del tipo especificado de la interfaz y del arreglo interno de Botones
```javascript
botonera.quitarBoton('guardar');
``` 
### getEstado()
retorna el estado actual de la botonera