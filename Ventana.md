# Ventana
este objeto encapsula las ventanas que conforman una interfaz y todos los sectores que pueden incluir dentro de ellas. este objeto presenta la siguiente estructura.
```javascript
ventana(atributos) : {
  titulo(atributos) : {
    nodo : DOM,
    atributos : Object,

    construirNodo()
  }
  sector(atributos) : {
    nodo : DOM,
    atributos : Object,
    campos : Array,
    clases : Array,

    construirNodo()
    agregarFormulario(consformulario)
    desvanecerNodo()
  }
  atributos : Object,
  estado : String,
  sectores : Array,
  nodo : DOM,
  clases : Array

  construirNodo()
  agregarSector(atributos)
  buscarSector(nombre)
  quitarSector(nombre)
  desvanecerSector(nombre)
  agregarTitulo(atributos)
  destruirNodo();
}
```
Como se puede observar en la estructura, este objeto esta conformado por otro objeto llamado [**Sector**]((https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Sector)
## Indice
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#atributos)
* [atributos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#atributos)
* [estado](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#estado)
* [sectores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#sectores)
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#nodo)
* [clases](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#clases)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#metodos)
* [construirNodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#construirnodo)
* [agregarSector](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregarSectoratributos)
* [buscarSector](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#buscarSectornombre)
* [quitarSector](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#quitarSectornombre)
* [desvanecerSector](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#desvanecerSectornombre)
* [agregartitulo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#agregartituloatributos)
* [destruirNodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#destruirNodo)

[**Objeto Constructor**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#objetoconstructor)
* [tipo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#tipo)
* [nombre](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#nombre)
* [titulo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#titulo)
* [sectores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#sectores)
* [clases](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera#clases)

## Atributos:
### atributos
Este atributo guarda el ***Objeto Constructor***  de la ventana el cual se estrudiara a profundidad en apartados inferiores y dicho objeto posee la siguiente estructura:
```javascript
{
  tipo: 'tipo',
  nombre: 'Ventana',
  titulo:{
    html: 'Titulo',
    tipo: 'liso'// liso o basico
  },
  sectores:[], //los sectores
  clases : ['clase1','clase2']
}
```
### estado
Atributo de tipo *String* con el estado actual de la ventana;
### nodo
nodo DOM de la ventana
### sectores
Arreglo de los objetos [**Sector**]((https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Sector) agregados a la ventana.
### clases
Arreglo de los objetos clases(CSS) agregadas a la ventana de forma dinamica.
## Métodos
### construirNodo()
Método que es invocado en la creacion del objeto, que se encarga de armar la estructura tanto lógica como física de dicha ventana
### agregarSector()
funcion con la cual puedeas agregar sectores a la ventana, esta recibe como parametro un ***Objeto Constructor*** de [**Sector**]((https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Sector)
### buscarSector(nombre)
retorna el sector con el nombre pasado como parametro para su utilizacion.
### quitarSector(nombre)
elimina tando fisica como logicamente el sector con el nombre pasado cmo parametro.
### desvanecerSector(nombre)
realiza la misma funcionn que *quitarNodo* solo que lo realiza con una transicion de salida
### agregarTitulo(atributos)
agregar un titulo a la ventana con los parametros pasados en el **objeto** atributos.
### destruirNodo()
detruye el nodo de la ventana en cuestion.
## ObjetoConstructor
el objeto constructor que utiliza este objeto posee la siguiente estructura:
```javascript
{
  tipo: 'tipo',
  nombre: 'Ventana',
  titulo:{
    html: 'Titulo',
    tipo: 'liso'// liso o basico
  },
  sectores:[], //los sectores
  clases : ['clase1','clase2']
}
```
### tipo
este valor afecta los estilos ***CSS*** dado que lo asigna como atributo vacio sobre la marca HTML principal de la ventana.
### nombre
atributo de suma importancia ya que este es el utilizado oara identificar a la ventana.
### titulo
***objeto constructor*** del titulo de la ventana. posee 2 atributos principales:
* html: contenido html titulo es decir lo que se mostrara en la interfaz.
* tipo: los estilos que seran aplicados sobre el mismo.

### sectores
**Array** con todos los objetos constructores de los objetos [**Sector**]((https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Sector), que seran construidas al moemnto en que se crea la ventana.
### clases
**Array** con las clases que seran añadidas dinamicamente en el momento que se construya la ventana
