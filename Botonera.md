# Botonera
este objeto es la encapsulacion de la botonera de la interfaz, ademas de todo el funcionamiento de la misma, este objeto posee la siguiente estructura:
```javascript
Botonera(estructura): {
  Boton(atributos):{
    atributos: Object,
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
    agregarBoton(objCons)
    agregarEfectos()
    buscarBoton(tipo)
    listarBotones()
    quitarBoton(tipo)
    quitarBotones(botones)
    getEstado()
}
```
como se puede observar en la estructura anterior el posee un objeto interno llamado **Boton** de los cuales existen varios tipos predeterminados con sus respectivos estilos para su uso que son:

* abrir
* nuevo
* guardar
* detalle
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
* [agregarEfectos()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarefectos)
* [buscarBoton(tipo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#buscarbotontipo)
* [listarBotones()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#listarbotones)
* [agregarBoton(objCons)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarbotonobjcons)
* [agregarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarbotonesbotones)
* [quitarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#quitarbotonesbotones)
* [quitarBoton(tipo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#quitarbotontipo)
* [gestionarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#gestionarbotonesbotones)
* [getEstado()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#getestado)

## Atributos:
### estructura
Este atributo de tipo *Array* guarda la estructura que le fue pasada al objeto creador como parametro como por ejemplo:
```javascript
estructura = ['abrir','nuevo',{tipo:'buscar'}];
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
Agrega todos los botones que se encuentran en el arreglo *estructura* del objeto, se aconseja no utilizarlo luego de la creación del objeto, y si se quieren agregar botones usar la función [agregarBotones(botones)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarbotonesbotones) 
### agregarEfectos()
funcion que agrega el funcionamiento a la botonera
### buscarBoton(tipo)
Busca y retorna un **Boton** del tipo especificado. ejemplo
```javascript
var botonNuevo = botonera.buscarBoton('nuevo');
``` 
### listarBotones()
Muestra por consola una lista con los botones agregados
### agregarBoton(objCons)
Agrega un **Boton** con las características especificadas en el **Objeto Costructor** a la botonera si dicha botonera esta activa el **Boton** aparecera con su transición.
existen 2 maneras de usar esta funcion: 

* Usando el **Objeto Constructor** basico de botones, es decir un string con el tipo solamente. Ejemplo
```javascript
botonera.agregarBoton('guardar');
``` 
* O usando el **Objeto Constructor** complejo en el cual se especifica tipo y funcionamiento. Ejemplo:
```javascript
botonera.agregarBoton({
   tipo:'guardar',
   click: function(boton){
      console.log(boton)
   }
});
```
### agregarBotones(botones)
Recibe un arreglo con los **Objeto Constructor** de los botones a agregar y dichos botones serán agregados a la interfaz, si la botonera se encuentra activa dichos botones aparecerán en la interfaz uno por uno con su propia transición. Ejemplo:
```javascript
botonera.agregarBotones(['redactar','guardar']);
``` 
### quitarBotones(botones)
Recibe un arreglo con los tipos de los botones a quitar y dichos botones serán quitados a la interfaz, si la botonera se encuentra activa dichos botones desaparecerán en la interfaz uno por uno con su propia transición. Ejemplo:
```javascript
botonera.quitarBotones(['redactar','guardar']);
``` 
### quitarBoton(tipo)
Elimina el **Boton** del tipo especificado de la interfaz y del arreglo interno de Botones
```javascript
botonera.quitarBoton(['guardar']);
``` 
### gestionarBotones(botones)
Recibe un *Objeto* con 2 arreglos, agregar y quitar; en cada uno de ellos van los botones que se van a agregar o a quitar,
de modo que esta funcion se encarga que ellos salgan y entren de la interfaz de la manera correcta. 
```javascript
botonera.gestionarBotones({
   quitar:[
      'eliminar',
      {
         tipo:'detalle',
         click: function(boton){console.log(boton)}
      },
   ],
   agregar:[
      {
         tipo: 'guardar',
         click: function(boton){console.log('guardo')}
      },
      'nuevo'
   ]
});
``` 
### getEstado()
retorna el estado actual de la botonera