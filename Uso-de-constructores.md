# ¿Que es un Constructor?
un constructor es un **Objeto** de javascript creado usando la notación literal de objetos, el cual tiene la función de guardar todos los elementos que se van a necesitar a la hora de crear un formulario para una **entidad** en especifico
# Anatomía de un Constructor
Un constructor puede poseer todos los atributos que considere necesario el programador, pero respetando la estructura básica que vamos a estudiar a continuación:
```javascript
entidad = {
  nombre:'entidad',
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