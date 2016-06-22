# Menu
El menu lateral que posee la aplicacion y qu sirve de navegacion por la misma. esta conformada por [**SubCapa**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/SubCapa(Menu))
```javascript
Menu : {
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

  estado: string,
  capaActiva: SubCapa,
  partes: array, 
  nodo: DOM,
  intervaloCarga: numeric,

  Metodos
    construir()
    abrirMenu()
    activarCapa(capa) 
    getEstado()
    avanzar(nodo)
    regresar() 
    cambiarTitulo(texto)
    activarSelecionado(capa)
    buscarRuta(capa)
}

```
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#atributos) 
* [estado](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#estado)
* [capaActiva](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#capaActiva)
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#nodo)
* [intervaloCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#intervaloCarga)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#metodos)
* [construir()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#construir)
* [abrirMenu()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#abrirMenu)
* [activarCapa(capa)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#activarcapacapa)
* [getEstado()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#getEstado)
* [avanzar(nodo)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#avanzarnodo)
* [regresar()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#regresar)
* [cambiarTitulo(texto)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#cambiartitulottexto)
* [activarSelecionado(capa)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#activarselecionadocapa)
* [buscarRuta(capa)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#buscarruta)

## Atributos
### estado
*String* con el estado actual del objeto.
### capaActiva
guarda un Objeto de tipo **Subcapa** que es la se encuentra activa en este momento.
### nodo
nodo **DOM** del Objeto
### intervaloCarga
ID del intercalo de carga del menu. solo para funcionamieto interno
## Metodos
### construir()
función que encarga de la construcción completa del **Menu**
### abrirMenu()
muestra u oculta el **Menu** en la interfaz
### activarCapa(capa)
activa la **SubCapa** enviada como parametro, es decir la vuelve visible, pero no esconde la que estaba activa antes de ella.
### getEstado()
### avanzar(nodo)
función que utiliza el enlace del nodo recibido para mover una capa hacia *adelante* en el **Menu**
### regresar()
función que mueve una capa hacia *atras* en el **Menu**.
### cambiarTitulo(texto)
Cambia el titulo del menu por el pasado como parametro
### activarSelecionado(capa)
activa la capa del elemento seleccionado
### buscarRuta(capa)
busca la ruta desde la raiz hasta la **SubCapa** pasada como parametro