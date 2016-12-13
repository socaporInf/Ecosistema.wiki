# Maestros
Un maestro es un archivo que permite la *inclusión*,*modificación* y *eliminación* de registros de una entidad en especifico.
con la utilización de esta librería, la construcción de maestros es bastante sencilla, solo consta de 2 archivos básicos para su construcción, Un archivo **HTML** y **JAVASCRIPT**.

## JAVASCRIPT
el archivo javascript guarda el **Objeto** constructor usado por la librería para construir dicho formulario, este objeto esta descrito en el [Manual para el uso de constructores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/uso-de-constructores) de forma mas detallada.
```javascript
entidad = {
  nombre:'entidad',
  modulo: 'modulo',
  campo_nombre: 'nombre ',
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
};
```

## HTML
este archivo es el esqueleto del formulario, donde se construirá todo y se añadiran las dependencias necesarias para el correcto uso de la libreria.
```HTML
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<meta charset="UTF-8">
	<link href='https://fonts.googleapis.com/css?family=Open+Sans|Oswald' rel='stylesheet' type='text/css'>
	<link rel="stylesheet" type="text/css" href="css/cuerpo.css">
	<link rel="stylesheet" type="text/css" href="css/menu.css">
	<link rel="stylesheet" type="text/css" href="css/formulario.css">
</head>
<body>
	<div contenedor></div>
</body>
<!-- scripts que construyen la interfaz y su funcionamiento -->
<script type="text/javascript" src='js/motorRegistros.js'></script>
<script type="text/javascript" src='js/constructor.js'></script>
<!-- scripts Objeto que encapsula todo el funcionamiento del maestro-->
<script type="text/javascript" src='../../lib/Rhino/plugins/O_Maestro.js'></script>
<!-- script con el constructor del formulario-->
<script type="text/javascript" src='js/entidad.js'></script>

<script type="text/javascript">
/*-----------------------------Inicialiazacion de formulario--------------------------------------------------*/
	//arranca la sesion
	var sesion = new Sesion();

	//arranca el motor de registros que se comunica con BD
	var torque = new Motor('entidad'); //el nombre de la entidad con el fin de hacer las busquedas

	//Inicialiazion de UI(Interfaz De Usuario)
	var UI = new Arquitecto(); //el objeto con el cual se interactua con la interfaz de usuario
	UI.agregarConstructor(entidad); //el nombre de la variable que guarda el objetoConstructor en el entidad.js
	UI.configure({
		maestro:{
			entidad: torque.entidadActiva
		},
		botonera:{
			botones:['nuevo','abrir']
		}
	});

	sesion.obtenerSesion(); //obtengo la sesion de usuario actual

/*-------------------------Fin Inicialiazacion de formulario--------------------------------------------------*/
</script>
</html>

```
en el espacio del **HEAD** se agregan las dependencias de estilos para la correcta visualización de la interfaz
```HTML
<head>
	<title></title>
	<meta charset="UTF-8">
	<link href='https://fonts.googleapis.com/css?family=Open+Sans|Oswald' rel='stylesheet' type='text/css'>
	<link rel="stylesheet" type="text/css" href="css/cuerpo.css">
	<link rel="stylesheet" type="text/css" href="css/menu.css">
	<link rel="stylesheet" type="text/css" href="css/formulario.css">
</head>
```

Luego en el **BODY** debe de existir un contenedor para interfaz,para lo cual agregamos una marca *DIV* con el atributo contenedor
```HTML
<body>
	<div contenedor></div>
</body>
```
Este contenedor es donde la librería armara toda la interfaz.

Continuamos agregando la librería y todas las dependencias necesarias para el arranque del maestro.
```HTML
<!-- scripts que construyen la interfaz y su funcionamiento -->
<script type="text/javascript" src='js/motorRegistros.js'></script>
<script type="text/javascript" src='js/constructor.js'></script>
```
El archivo `motorRegistros.js` guarda todo el funcionamiento de la conexión entre el cliente y el servidor y el archivo `constructor.js` es donde esta la librería de la interfaz.

```HTML
<!-- scripts Objeto que encapsula todo el funcionamiento del maestro-->
<script type="text/javascript" src='../../lib/Rhino/plugins/O_Maestro.js'></script>
```
Luego se agrega el plugin ```plugins/O_Maestro.js``` que se encargara de la construccion y funcionamiento del maestro

Avanzando con el maestro y luego de tener la libreria y el plugin agregados, pasamos a incluir el **Objeto Constructor** creado anteriormente a la vista.
```HTML
<!-- script con el constructor del formulario-->
<script type="text/javascript" src='js/entidad.js'></script>
```
Ya con esto culminado estamos listo para la Inicializacion del maestro, es decir listo para darle las primeras ordenes a la librería.
Las primeras 2 ordenes es la instanciasion de los Objetos **sesion** y **torque**. El objeto **Sesion** se encarga de todos los metodos correspondientes a la sesion de usuario, es decir de parte de la seguridad del sistema y el objeto **torque** es que se utiliza cuando se va a realizar cualquier comunicacion entre **Cliente** y **Servidor**.
```javascript
//arranca la sesion
var sesion = new Sesion();

//arranca el motor de registros que se comunica con BD
var torque = new Motor('entidad'); //el nombre de la entidad con el fin de hacer las busquedas
```

Llego el momento de Inicializar la interfaz, luego de culminado este paso la interfaz se construira por completo si realizamos de manera correcta los pasos anteriores.
los pasos a realizar son 3:

1- instancio el objeto arquitecto en la variable UI

2- agrego el constructor creado en el archivo **javascript**

3- lo configuro pasandole los valores predeterminados de construccion
```javascript
//Inicialiazion de UI(Interfaz De Usuario)
var UI = new Arquitecto(); //el objeto con el cual se interactua con la interfaz de usuario
UI.agregarConstructor(entidad); //el nombre de la variable que guarda el objetoConstructor en el entidad.js
UI.configure({
	maestro:{
		entidad: torque.entidadActiva
	},
	botonera:{
		botones:['nuevo','abrir']
	}
});
```

Para finalizar le decimos al objeto **sesion** que nos obtenga los valores de la sesión activa, si no existe alguna, dicho objeto lo redirecciona a la parte exterior del sistema
```javascript
sesion.obtenerSesion(); //obtengo la sesion de usuario actual
```
