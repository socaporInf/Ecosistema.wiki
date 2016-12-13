# ¿Que es un Constructor?
un constructor es un **Objeto** de javascript creado usando la notación literal de objetos, el cual tiene la función de guardar todos los elementos que se van a necesitar a la hora de crear un formulario para una **entidad** en especifico
# Anatomía de un Constructor
Un constructor puede poseer todos los atributos que considere necesario el programador, pero respetando la estructura básica que vamos a estudiar a continuación:
```javascript
entidad = {
  nombre:'entidad',
  modulo: 'modulo',
  campo_nombre: 'titulo',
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
  ],
  botones: [
    consulta:{
        agregar: [
          {
            tipo:'detalle',
            click: function(boton){console.log(boton)}
          }
        ],
        quitar:[]
    },
    nuevo:{
        agregar: [],
        quitar:['detalle']
    }
  ]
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
## titulo:
el titulo que mostrara dicho formulario
## altura:
la altura en caracteres numéricos que sera convertido en pixels para la altura de dicho formulario.
## campos:
un **Arreglo** con *Objetos* constructores de campos a mostrar en la interfaz.
un ejemplo de *Objeto constructor* de campos es el siguiente:
```javascript
{
   tipo : 'campoDeTexto',
   parametros : {
     titulo:'Descripcion',
     nombre:'descripcion',
     tipo:'area',
     eslabon:'area',
     usaToolTip:true
   }
}
```
## botones:
un arreglo que contiene los  **Objeto Constructor** de los **Boton** y en que operaciones en cual seran usardos dichos botones mateniendo la sigueinte estructura:
```javascript
  botones: [
    "operacion1":{
      quitar:[
        //botones a quitar de la interfaz en dicha operacion
      ],
      agregar:[
        //botones a agregar en dicha operacion
      ]
    },
    "operacion2":{
      quitar:[
        //botones a quitar de la interfaz en dicha operacion
      ],
      agregar:[
        //botones a agregar en dicha operacion
      ]
    }
  ]
```
Un ejemplo basico de un objeto constructor para objetos seria el siguiente:
```javascript
{
   tipo:'detalle',
   click: function(boton){console.log(boton)}
}
```
***Nota:*** los botones agregados o quitados por este metodos son aquellos que estan en la botonera principal del documento, es decir del objeto  [Botonera](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera)
