# ¿Que es un Constructor?
un constructor es un **Objeto** de javascript creado usando la notación literal de objetos, el cual tiene la función de guardar todos los elementos que se van a necesitar a la hora de crear un formulario para una **entidad** en especifico
# Anatomía de un Constructor
Un constructor puede poseer todos los atributos que considere necesario el programador, pero respetando la estructura básica que vamos a estudiar a continuación:
```javascript
entidad = {
  nombre:'entidad',
  modulo: 'modulo',
  campo_nombre: 'titulo',
  nuevo:{
    titulo: 'Entidad',
    altura: 400,
    campos:[
      {
        tipo : 'campoDeTexto',
        parametros : {requerido:true,titulo:'Titulo',nombre:'titulo',tipo:'simple',eslabon:'simple',usaToolTip:true}
      },{
        tipo : 'campoDeTexto',
        parametros : {titulo:'Descripcion',nombre:'descripcion',tipo:'area',eslabon:'area',usaToolTip:true}
      }
    ]
  },
  modificar:{
    altura: 300,
    campos: [
      {
        tipo : 'campoEdicion',
        parametros : {titulo:'Descripcion',nombre:'descripcion',tipo:'area'}
      }
    ],
    botones: [
       {
         tipo:'detalle',
         click: function(boton){console.log(boton)}
       }
    ]
  }
};
```
## nombre
en este atributo se guarda el nombre de la entidad, este campo es muy importante debido a que es el nombre que se utilizara en las peticiones al servidor.
`nombre:'entidad'`
## modulo
este atributo es de vital importancia debido a que guarda el nombre del modulo(carpeta en el servidor) donde buscara el motor a la hora de hacer una peticion al servidor, si no se coloca este atributo, cualquier formulario creado con este constructor no podra conectar con el servidor de manera correcta
## campo_nombre
en este atributo se usa cuando la entidad no tiene un campo **nombre**, y se quiere mostrar ese campo en las listas, como por ejemplo un maestro que el campo que quiera mostrar en la lista sea el campo titulo, en este espacio se especifica el nombre de ese campo, en este caso que estamos estudiando seria **titulo**, y la propiedad se colocaría de esta forma:
`campo_nombre:'titulo'`
## nuevo
este atributo es otro **Objeto** que me guardara los elementos necesarios para crear un formulario para ingresar un registro nuevo de dicha entidad.
este Objeto posee tres atributos:

###titulo:
el titulo que mostrara dicho formulario
###altura:
la altura en caracteres numéricos que sera convertido en pixels para la altura de dicho formulario.
###campos:
un **Arreglo** con *Objetos* constructores de campos a mostrar en la interfaz.
un ejemplo de *Objeto constructor* de campos es el siguiente:
```javascript
{
   tipo : 'campoDeTexto',
   parametros : {titulo:'Descripcion',nombre:'descripcion',tipo:'area',eslabon:'area',usaToolTip:true}
}
```
###botones:
un arreglo con los **Objeto Constructor** de los **Boton** que quieren que aparescan al momento de ingresar un registro nuevo.

ejemplo:
```javascript
{
   tipo:'detalle',
   click: function(boton){console.log(boton)}
}
```
## modificar
posee una estructura muy similar al **Objeto** nuevo solo que los campos que las conforman son solo de tipo **CampoEdicion**.
sus atributos son:

###altura:
la altura en caracteres numéricos que sera convertido en pixels para la altura de dicho formulario.
###campos:
un **Arreglo** con *Objetos* constructores de campos a mostrar en la interfaz, pero solo utilizar **CampoEdicion**.

un ejemplo de *Objeto constructor* de campos es el siguiente:
```javascript
{
  tipo : 'campoEdicion',
  parametros : {titulo:'Descripcion',nombre:'descripcion',tipo:'area'}
}
```
###botones:
un arreglo con los **Objeto Constructor** de los **Boton** que quieren que aparezcan al momento de modificar un registro.

ejemplo:
```javascript
{
   tipo:'detalle',
   click: function(boton){console.log(boton)}
}
```
