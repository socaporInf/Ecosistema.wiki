# Maestros
Un maestro es un archivo que permite la *inclusión*,*modificación* y *eliminación* de registros de una entidad en especifico.
con la utilización de esta librería, la construcción de maestros es bastante sencilla, solo consta de 2 archivos básicos para su construcción, Un archivo **HTML** y **JAVASCRIPT**.

## JAVASCRIPT
el archivo javascript guarda el **Objeto** constructor usado por la librería para construir dicho formulario, este objeto esta descrito en el [Manual para el uso de constructores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/uso-de-constructores) de forma mas detallada.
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
    ]
  }
};
```

## HTML
este archivo es el esqueleto del formulario, donde se construirá todo y se añadiran las dependencias necesarias para el correcto uso de la libreria.
```javascript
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
		formulario:{
			entidad: torque.entidadActiva,
			usoConstructor: true
		},
		botonera:{
			botones:['buscar','nuevo','abrir']
		}
	});

	sesion.obtenerSesion(); //obtengo la sesion de usuario actual

/*-------------------------Fin Inicialiazacion de formulario--------------------------------------------------*/
</script>
</html>

```