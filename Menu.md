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
* [partes](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#partes)
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#nodo)
* [intervaloCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#intervaloCarga)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#metodos)
* [construirNodo()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Menu#construirnodo)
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
### capaActiva
### partes
### nodo
### intervaloCarga
## Metodos
### construirNodo()
### construir()
### abrirMenu()
### activarCapa(capa)
### getEstado()
### avanzar(nodo)
### regresar()
### cambiarTitulo(texto)
### activarSelecionado(capa)
### buscarRuta(capa)