# Campo Identificacion
este campo guarda todo el funcionamiento de el campo identificacion ya sea rif o Cedula, dependiendo de lo que se le pase como `tipo` en el objeto creador

este objeto es considerado un campo para los formularios.

este objeto presenta la siguiente estructura:
```javascript
campoIdentificacion(atributos): {
    nombre: String,
    requerido: booleano,
    titulo: String,
    tipo: String,
    //partes del objeto
    comboLetra: ComboBox,
    campoNumero: CampoDeTexto,
    campoFinal: CampoDeTexto,
    nodo: DOM

  Metodos:
    construirNodo()
    captarValor()
    captarNombre()
    captarTipo()
    captarRequerido()
}
```
## Atributos
### nombre:
**String** con el nombre pasado como en el objeto creador.
### requerido
**booleano** especificando si es requerido o no.
### titulo
**String** que se muestra en la interfaz como titulo del campo.
### tipo
este atributo es muy importante debido a que es él el que determina el commportamiento del campo, si es `tipo: 'cedula'` solo muestra el combo con la letra y el campo con los numeros, pero si es `tipo: 'rif'` muestra las 3 partes del campo.
### comboLetra
objeto de tipo [**ComboBox**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/ComboBox) con la letra de identificacion.
### campoNumero
objeto de tipo [**CampoDeTexto**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/CampoDeTexto) con el valor de os numeros.
### campoFinal
objeto de tipo
[**CampoDeTexto**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/CampoDeTexto) solo disponible cuando `tipo: 'rif'`.
### nodo:
Nodo **DOM** del campo
## Métodos
### construirNodo()
metodo encargado de construir la interfaz del objeto
### captarValor()
retorna el valor actual del campo
### captarNombre()
retorna el nombre o name del campo
### captarTipo()
retorna el tipo de **campoIdentificacion** del objeto, ya sea ***rif*** o ***cedula***
### captarRequerido()
retorna si el campo es requerido o no en el formulario. esta función facilita mucho la validación de los formularios con estos campos.
## ObjetoConstructor
el objeto constructor de este campo posee la siguiente estructura:
```javascript
{
  nombre: 'rif',
  requerido:true,
  titulo: 'Cedula',
  tipo: 'Cedula'
}
```
### requerido
este valor facilita las validaciones de los formularios con la utilización del metodo `captarRequerido()`
### titulo
texto que se muestra en la interfaz de usuario
### nombre
name del campo, el cual es usado en la clase para guardar los datos del campo dentro de la base de datos.
si este parametro no es colocado, la informacio llenada no saldra del cliente.
### tipo
tiene 2 valores:
* rif: muestra las 3 partes del campo;
* cedula: solo muestra 2 partes la letra y campo numerico;
