# Sector
este objeto es hijo del objeto [**Ventana**]((https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Ventana), y encapsula todo el funcionamiento e interaccion con dichos sectores. este objeto posee la siguiente estructura.
```javascript
sector(atributos) : {
  nodo : DOM,
  atributos : Object,
  clases : Array,

  construirNodo()
  agregarFormulario(consformulario)
  desvanecerNodo()
}
```
## Atributos:
### nodo
nodo DOM del Sector
### atributos
Este atributo guarda el ***Objeto Constructor***  del sector el cual se estrudiara a profundidad en apartados inferiores y dicho objeto posee la siguiente estructura:
```javascript
{
  {
    nombre: 'nombre', //puede ser lo que sea
    html: 'html'
  }
}
```
### clases
Arreglo de los objetos clases(CSS) agregadas al sector de forma dinamica.
## Métodos
### construirNodo()
Método que es invocado en la creacion del objeto, que se encarga de armar la estructura tanto lógica como física de dicho sector.
### agregarFormulario(consformulario)
esta funcion permite agregar un formulario al sector y coloca en el atributo ``` sector.formulario``` para su administracion.
el parametro que recibe de poseer la siguiebte estructura para su correcto funcionamiento:
```javascript
{
  nombre: 'form'+entidad, //puede ser lo que sea
  formulario: UI.buscarConstructor(entidad),
  tipo: 'operacion',// modificar o nuevo
  registro: registro,
}
```
