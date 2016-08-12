# ComboBox
la encapsulacion del funcionamiento y la creación de un combo
este objeto presenta la siguiente estructura:
```javascript
combobox(info): {
  data: Object,
  estado: string,
  nodo: DOM,

    construir()
    agregarOpciones()  
    agregarOpcion(opcion)
    seleccionarOpcion(opcion)
    captarValor()
    captarNombre()
    captarRequerido()
    habilitar()
    deshabilitar()

}
```
##Atributos
###data:
**objetoConstructor** pasado como parametro.
###estado:
**String** con el estado actual del objeto.
###nodo:
este es el nodo DOM que se crea y contiene dicho objeto y el cual es colocado en la interfaz
##Métodos
###construir()
funcion encargada de armar el nodo **DOM** y colocarlo en la interfaz
###agregarOpciones()
agrega las opciones que forman parte del **objetoConstructor** en el atributo opciones
###agregarOpcion(opcion)
agrega la opcion pasada como parámetro a la interfaz. las opciones deben tener la siguiente estructura:
```javascript
{nombre:'texto que se muestra',codigo:'valor del campo'}
```
###seleccionarOpcion(opcion)
coloca como seleccionado la opcion que se le pase como parametro con la estructura expuesta en el punto anterior
###captarValor()
retorna el valor de la opcion seleccionada
###captarNombre()
retorna el nombre de la opcion seleccionada
###captarRequerido()
retorna si el campo es requerido o no en el formulario en forma de booleano
###habilitar()
habilita el click sobre el combo
###deshabilitar()
deshabilita la capa de seleccion de opciones del combo
##ObjetoConstructor
el objeto constructor de este campo posee la siguiente estructura:
```javascript
{
  nombre:'tipoComponente',
  titulo:'Tipos de Componente',
  requerido: true
  eslabon : 'area',
  sinTitulo : true,
  //existen 2 formas de cargar las opciones  
  //pasandolas como un arreglo en el atributo opciones
  opciones: [
	   {codigo:'S',nombre:'Sistemas'}
  ],
  //o pasando la peticion que utilizara para pedirlas a la base de datos
  peticion:{
     modulo: "modulo al que pertenece",
     entidad: "esta entidad",
     operacion: "operacion a realizar"
  }
}
```
###nombre:
el nombre del campo en general
###titulo:
el texto que se mostrara en la interfaz de usuario
###requerido:
si el campo es requerido o no
###eslabon
es el ancho que ocupa el campo en el formulario.
este posee 2 valores:
* simple: ocupa una tercera parte del ancho del formulario
* area: ocupa todo el ancho del formulario
### sinTitulo:
es un valor **booleano** para verificar si mostrar el titulo como primera opcion o no
###opciones:
arreglo que guarda las opciones que se crearan al construir el objeto, las opciones deben poseer la estructura expuesta en el punto [agregarOpcion(opcion)](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/ComboBox#agregaropcionopcion)
