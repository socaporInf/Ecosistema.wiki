# CampoDeTexto
encapsula todo el funcionamiento y la construccion de un campo de texto para los formularios, puede ser desde un campo de texto normal, un area de texto grande o un campo password dependiendo de la estructura del **objetoConstructor** que se utilice para construirlo.
este objeto es considerado un campo para los formularios.
este objeto presenta la siguiente estructura:
```javascript
campodetexto(info): {
  data: Object,
  estado: string,
  nodo: DOM,

    construir()
    captarValor()
    captarNombre()
    captarTipo()
    captarRequerido()
}
```
##Atributos
###data:
guarda el **objetoConstructor** que se uso para construirlo
###estado:
**String** con el estado actual del objeto
###nodo:
Nodo **DOM** del campo
##Métodos
###construir()
metodo encargado de construir la interfaz del objeto
###captarValor()
retorna el valor actual del campo
###captarNombre()
retorna el nombre o name del campo
###captarTipo()
retorna el tipo de **campoDeTexto** del objeto, ya sea ```input[type='text']```, `input[type='password']` o `textarea`
###captarRequerido()
retorna si el campo es requerido o no en el formulario. esta función facilita mucho la validación de los formularios con estos campos.
##ObjetoConstructor
el objeto constructor de este campo posee la siguiente estructura:
```javascript
{
  requerido: true,
  titulo:'titulo que se muestra en la interfaz',
  nombre:'name del campo',
  tipo:'simple',
  eslabon:'simple',
  max: 10,
  usaToolTip:true
}
```
###requerido
este valor facilita las validaciones de los formularios con la utilización del metodo `captarRequerido()`
###titulo
texto que se muestra en la interfaz de usuario
###nombre
name del campo, el cual es usado en la clase para guardar los datos del campo dentro de la base de datos.
si este parametro no es colocado, la informacio llenada no saldra del cliente.
###tipo
tiene 3 valores:
* simple: para que use un input[type='text'];
* area: es un campo ligeramente mas alto, un textarea;
* password: campo para contraseñas, un input[type='password']
###eslabon
es el ancho que ocupa el campo en el formulario.
este posee 2 valores:
* simple: ocupa una tercera parte del ancho del formulario
* area: ocupa todo el ancho del formulario
###max
valor numerico de la maxima cantidad de caracteres que admite el campo
###usaToolTip
booleano que si esta en `true` muestra el tooltip y en caso contrario no lo muestra
