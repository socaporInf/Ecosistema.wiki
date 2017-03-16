# Maestros Avanzados I
En la guia [Construcción de Maestros](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Construcci%C3%B3n-de-Maestros) se aprendio a construir un maestro basico, pero en algunas ocasiones queremos ir mas alla de un maestro basico debido a las necesidades a las cuales nos enfrentemos, la libreria nos permite ir un poco mas alla dependiendo y aqui explicare los casos mas comunes y como usa los ***Constructores*** para ayudarnos a lograr lo que necesitamos. Los casos mas comunes son los siguientes:

1. Se necesita que la lista del maestro muestre mas de un campo dentrode la interfaz.

2. se necesita que los botones basicos realicen otras funciones aparte de lo que ya hacen, como una validacion antes de agregar un elemento **nuevo**, o cuando se vaya a **modificar** que no se habiliten todos los campos.

2. Agregar mas botones dentro de la botonera para mas funcionabilidades dentro del maestro en momentos especificos del flujo del maestro, es decir que cuando se vaya a **modificar** me aparesca otro boton aparte del **guardar**, o cuando **consulto** un elemento se me muestren las operaciones que puedo realizar sobre el aparte de **modificar** o **eliminar**.

## Primer Caso

Este caso es bastante sencillo de realizar dado que en la funcion donde se configura el objeto **UI** que se llama al objeto **Maestro**
```javascript
UI.configure({
	maestro:{
		entidad: torque.entidadActiva
	},
	botonera:{
		botones:['nuevo','abrir']
	}
});
```
con solo agregar la propiedad **lista** y especificar la cantidad de columnas que se quieran mostrar el mismo objeto **maestro** se encargara de mostrar esa cantidad de columnas. quedaria de esta manera:
```javascript
UI.configure({
	maestro:{
		entidad: torque.entidadActiva,
    lista:{
      columnas:2//aqui se especifica la cantidad
    }
	},
	botonera:{
		botones:['nuevo','abrir']
	}
});
```
## Segundo Caso

Sobre este caso nos encontramos que se necesita que los botones basicos del objeto **Maestro**(nuevo, modificar, guarda, eliminar) realicen otras funciones aparte de las preestablecidas para los mismos. De nuevo el objeto **maestro** nos permite tener un acercamiento desde la funcion donde se configura el objeto **UI** colocando la propiedad **botones** que seria un arreglo de **constructor** de botones usando los nombres de los botones basicos. si no conocen como es el constructor de botones les sugiero leer el objeto [Botonera](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Botonera) pero de todas maneras aqui un ejemplo:
```javascript
{
  tipo:'modificar',
  click: function(boton){
      console.log('modificar');
  }
}
```
Vamos a ser un poco mas practicos digamos que se necesita que al precionar modificar se necesita que me bloquee el el campo codigo para que este no pueda ser modificado.
se colocaria de la siguiente manera:
```javascript
{
  tipo:'modificar',
  click: function(boton){
    //obtnenemos el objeto maestro del objeto UI
    var maestro = UI.elementos.maestro;
    //activamos el proceso normal de modificacion
    maestro.modificar();
    //buscamos el campo codigo dentro del formulario
    var campo = maestro.forma.formulario.buscarCampo('codigo');
    //deshabilitamos el campo
    campo.deshabilitar();
  }
}
```
Luego que tenemos el constructor con las operaciones como se quieren, lo se agrega al arreglo antes mencionado:
```javascript
UI.configure({
	maestro:{
		entidad: torque.entidadActiva,
    botones:[{
      tipo:'modificar',
      click: function(boton){
        //obtnenemos el objeto maestro del objeto UI
        var maestro = UI.elementos.maestro;
        //activamos el proceso normal de modificacion
        maestro.modificar();
        //buscamos el campo codigo dentro del formulario
        var campo = maestro.forma.formulario.buscarCampo('codigo');
        //deshabilitamos el campo
        campo.deshabilitar();
      }
    }]
	},
	botonera:{
		botones:['nuevo','abrir']
	}
});
```
De este modo al momento de que se agregue este boton a la interfaz la libreria utilizara su **constructor** en vez de el preedeterminado para realizar la operacion.
## Tercer Caso
El acercamiento a este caso es poco diferente, dado que utilizaremos el objeto **constructor del formulario** para solvertar este caso.
```javascript
{
	nombre: 'entidad',//nombre de la entidad
 	modulo: 'global',//en caso de que se utilice modulos
	campo_nombre: 'nombre',//campo que se muestra en la interfaz en caso de que sea una sola columna
	titulo: 'Entidad',//titulo que se muestra en la interfaz
	altura: 170,//en px
	campos:[ //campos a mostrar en la interfaz
		{
			tipo: 'campoDeTexto',
			parametros:{
				nombre: 'codigo',
				requerido:true,
				titulo: 'Codigo',
				tipo:'simple',
				eslabon: 'simple',
				usaToolTip: true
			}
		},
		{
			tipo: 'campoDeTexto',
			parametros:{
				nombre: 'nombre',
				requerido:false,
				titulo: 'Nombre',
				tipo:'simple',
				eslabon: 'simple',
				usaToolTip: true
			}
		}
	]
};
```
tomando el constructor anterior como ejemplo( para mas informacion sobre constructores suguiero revisar el apartado de [Uso de Constructores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Uso-de-constructores)) le añadiremos el codigo correspondiente para que soporte otros botones dentro del flujo normal del maestro(nuevo,consulta,modificar), y como hacemos esto, se coloca otra propiedad llamada **botones** la cual es un arreglo con los eventos dentro del flujo antes mencionados:
```javascript
botones: {
  consulta:{
      //codigo
  },
  nuevo:{
      //codigo
  }
}
```
A su vez cada uno de los eventos es un objeto con 2 propiedades:

**agregar:** *Array* que guardaria los **constructores de botones** que queremos que se agreguen en ese momento.

**quitar:**  *Array* que guarda *Strings* o cadenas con el tipo que se quiere remover de la interfaz en el momento que se llega a ese evento.
```javascript
	consulta:{
		agregar: [
			{
				tipo:'detalle',
				click: function(boton){console.log(boton)}
			}
		],
		quitar:[]
}
```
Al agregar esto el objeto agregara el boton **detalle** en el momento que se realice una **consulta** pero esto no es todo necesitamos que este boton desaparesca cuando vamos a realizar un **nuevo** registro, para lo cual colocamos el *tipo* que del boton que agregamos en **consulta** dentro de quitar en el evento **nuevo**.
```javascript
	nuevo:{
		agregar: [],
		quitar:['detalle']
}
```
ya con esto estariamos listos y el constructor quedaria de la siguiente manera:
```javascript
{
	nombre: 'entidad',//nombre de la entidad
 	modulo: 'global',//en caso de que se utilice modulos
	campo_nombre: 'nombre',//campo que se muestra en la interfaz en caso de que sea una sola columna
	titulo: 'Entidad',//titulo que se muestra en la interfaz
	altura: 170,//en px
	campos:[ //campos a mostrar en la interfaz
		{
			tipo: 'campoDeTexto',
			parametros:{
				nombre: 'codigo',
				requerido:true,
				titulo: 'Codigo',
				tipo:'simple',
				eslabon: 'simple',
				usaToolTip: true
			}
		},
		{
			tipo: 'campoDeTexto',
			parametros:{
				nombre: 'nombre',
				requerido:false,
				titulo: 'Nombre',
				tipo:'simple',
				eslabon: 'simple',
				usaToolTip: true
			}
		}
	],
	botones: {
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
  }
};
```
