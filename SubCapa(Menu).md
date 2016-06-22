# SubCapa(Menu)
este Objeto contiene el funcionamiento de las capas que conforman el **Menu** y estas a su vez estan conformadas por [**Elementos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa))
```javascript
 SubCapa(yo,padre):{
    Elemento(data):{
      codigo: string,
      estado: string,
      contenido: string,
      nodo: DOM,
      enlace: URL,

      Metodos
        construirNodo()
    }
    estado: string,
    nodo: DOM,
    elementos: Array,
    codigo: string,
    padre: Privilegio,
    yo: Privilegio,
    hijos: array,

    Metodos
      construir()
      agregarElemento(contenido,enlace,selecionado)
      buscarElemento(codigo)
  }
```
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#atributos) 
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#nodo)
* [estado](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#estado)
* [elementos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#elementos)
* [codigo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#codigo)
* [padre](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#padre)
* [yo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#yo)
* [hijos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#hijos)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#metodos)
* [construirNodo()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#construirNodo)
* [agregarElemento(contenido,enlace,selecionado)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#agregarelementocontenidoenlaceselecionado)
* [buscarElemento(codigo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu)#buscarelementocodigo)

## Atributos
###nodo
nodo **DOM** del objeto en la interfaz
###estado
Atributo *String* con el estado actual del Objeto
###elementos
atributo de tipo *Array* que guarda todos los objetos **Elemento** que conforman a la **SubCapa**
###codigo
Atributo de tipo *String* utilizado para las busquedas de dichos Objetos
###padre
**SubCapa** padre de esta
###yo
Objeto **SubCapa**, funciona como referencia a si mismo
###hijos
atributo de tipo *Array* con los objetos **SubCapa** hijos de esta
## Metodos
### construirNodo
### agregarElemento(contenido,enlace,selecionado)
permite agregar un objeto elemento a la interfaz de dicha capa
### buscarElemento(código)
retorna el **Elemento** que coincida con código pasado como parametro, en caso contrario retorna ```javascript false```