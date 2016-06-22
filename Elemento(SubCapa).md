# Elemento(SubCapa)
este objeto encapsula cada uno de los eslabones de las diferentes subcapas que forman el menu;
este posee la siguiente estructura
```javascript
Elemento(data):{
      codigo: string,
      estado: string,
      contenido: string,
      nodo: DOM,
      enlace: URL,

      Metodos
        construirNodo()
    }
```
##Indice
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#atributos) 
* [codigo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#codigo)
* [estado](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#estado)
* [contenido](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#contenido)
* [nodo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#nodo)
* [enlace](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#enlace)

[**Metodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#metodos)
* [construirNodo()](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Elemento(SubCapa)#construirnodo)

## Atributos
### codigo
Atributo de tipo *String* utilizado para las busquedas de dichos Objetos
### estado
Atributo *String* con el estado actual del Objeto
### contenido
*String* con el titulo que muestra el nodo **DOM** en el documento
### nodo
nodo **DOM** del objeto en la interfaz
### enlace
este atributo es un poco mas complicado y guarda el comportamiento total del **Menu**, dado que puede tener 3 tipo de comportamientos:

1. **>id**: cuando muestra esto significa que este elemento causara un movimiento hacia *adelante* en las capas ejemplo:`>1`
2. **<**: cuando muestra el símbolo < sigfica que causara un movimiento hacia *atras* en las capas
3. **enlace**: cuando este guarda un enlace de verdad causa un dirección a dicho enlace, ejemplo;`vis_Landing.html` 

## Metodos
### construirNodo
este método construye el nodo dom del elemento
 