#Arquitecto(UI)

este objeto se encarga de construir y almacenar todos los elementos que se utilicen dentro de la interfaz de usuario y presenta la siguiente estructura

```javascript
Arquitecto: {
  elementos: array,

    configure()
    crearVentanaModal(data)
    crearMensaje(mensaje)
    agregarVentana(ventana,contenedor)
    buscarVentana(nombre)
    quitarVentana(nombre)
    agregarCampos(campos,contenedor)
    agregarCampo(campo,contenedor)
    asignarValores(registro,contenedor)
    modificar(contenedor)
    agregarToasts(atributos)
    crearCuadroDeCarga(info,contenedor)
    iniciarCarga(info,callback)
    agregarCuadroCarga(cuadroCarga)
    removerCuadroCarga(nombre)
    buscarCuadroCarga(nombre)
    crearIcono(atributos)

}
```
##Indice
[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#atributos)
* [elementos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#elementos)

[**Métodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#metodos)
* [configure](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#configure)
* [crearVentanaModal](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearventanamodaldata)
* [crearMensaje](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearmensajemensaje)
* [agregarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarventanaventanacontenedor)
* [buscarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarventananombre)
* [quitarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#quitarventananombre)
* [agregarCampos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarCamposcamposcontenedor)
* [agregarCampo](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarcampocampocontenedor)
* [asignarValores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#asignarvaloresregistrocontenedor)
* [modificar](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#modificarcontenedor)
* [agregarToasts](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregartoastsatributos)
* [crearCuadroDeCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearcuadrodecargainfocontenedor)
* [iniciarCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#iniciarcargainfocallback)
* [agregarCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarcuadrocargacuadrocarga)
* [removerCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#removercuadrocarganombre)
* [buscarCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarcuadrocarganombre)
* [agregarConstructor](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarconstructorobjetoconstructor)
* [buscarConstructor](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarconstructornombre)
* [crearIcono](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearIconoatributos)

##Atributos:
###elementos:
este atributo es de tipo Array o arreglo, que guarda todos los elementos de la interfaz gráfica activos de momento

##Metodos:
###configure():
este metodo se encarga de evaluar el objeto de creación recibido como parámetro en el momento en que se crea la instancia del objeto arquitecto
aquí un ejemplo del objetos de creación:
```javascript
{
    formulario:{
       entidad: torque.entidadActiva,
       usoConstructor: true
    },
    botonera:{
       botones:['buscar','nuevo','abrir']
    }
}
```
###crearVentanaModal(data)
esta función recibe la información que contendrá la ventana modal en forma de objeto y posteriormente la construye y guarda dicha instancia de del objeto modaWindow(ventana modal) dentro de su arreglo elementos.modalWindow.
para mas referencia sobre el objeto modalWindow y que parámetros recibe **[presione aquí]**

###crearMensaje(mensaje)
haciendo uso del objeto ventana modal, esta función crea una ventana modal sencilla en forma de mensaje, recibiendo un objeto como parametro con la siguiente estructura:
```javascript
{
    tipo: 'tipo de mensaje ya sea error, advertencia o informacion',
    mensaje: 'el cuerpo del mensaje',
    titulo: 'texto de la cabecera del mensaje'
}
```
para mas referencia al objeto modalWindow **[presione aquí]**

###agregarVentana(ventana,contenedor)
esta función crea un objeto Ventana utilizando el objeto creador(ventana) y agregándolo al nodo DOM(contenedor) pasado junto a el como parámetro y lo añade a su arreglo de objetos en el siguiente formato `this.elementos.ventanas` que es otro arreglo que guarda todas la ventanas activas de momento, ademas de retornarla para su utilización. Este objeto posee mas métodos para manipular dicho arreglo, estas funciones las estudiaremos mas adelante.  
un ejemplo de objeto creador seria el siguiente:
```javascript
{
    tipo: 'arbol',
    nombre: 'formularioArbol',
    titulo:{
        html: 'Asignacion de Privilegios',
        tipo: 'inverso'
    },
    sectores:[
        {
            nombre:'arbol',
            html:'aqui va el arbol'
        },{
            nombre:'operaciones',
            html: '<button class="mat-text-but" guardar>Guardar cambios</button>'+
                  '<button class="mat-text-but" limpiar>Limpiar</button>'
        }
    ]
}
```
el atributo nombre dentro del objeto creador es muy importante dado que es utilizado para ubicar dicha ventana en el arreglo ventanas del objeto arquitecto.
para mas información sobre el objeto ventana **[presione aqui]**
###buscarVentana(nombre)
se le pasa como parámetro un **string** con el nombre de la ventana que estamos buscando, el cual fue definido dentro del objeto creador de la ventana cuando esta fue instanciada, y esta función nos retorna dicha ventana si la consigue y el valor **false** si no la consigue.
###quitarVentana(nombre)
 busca y remueve tanto de la interfaz como de el arreglo de `elementos.ventanas` la ventana con el nombre pasado como parámetro.
###agregarCampos(campos,contenedor)
permite agregar un arreglo(campos) de valores a un nodo DOM(contenedor) con la siguiente estructura
```javascript
[
    {
        tipo : 'campoDeTexto',
        parametros : {titulo:'Titulo',nombre:'titulo',tipo:'simple',eslabon:'simple',usaToolTip:true}
    },{
        tipo : 'campoDeTexto',
        parametros : {titulo:'Color',nombre:'color',tipo:'simple',eslabon:'simple',usaToolTip:false}
    },{
        tipo : 'campoDeTexto',
        parametros : {titulo:'Enlace',nombre:'enlace',tipo:'simple',eslabon:'simple',usaToolTip:false}
    },{
        tipo: 'comboBox',
        parametros : {
            nombre:'tipoComponente',
            titulo:'Tipos de Componente',
            eslabon : 'area',
            opciones: [
                {codigo:'S',nombre:'Sistemas'},
                {codigo:'F',nombre:'Formulario'},
                {codigo:'R',nombre:'Reporte'},
                {codigo:'M',nombre:'Modulo'}
            ]
        }
    },{
        tipo : 'campoDeTexto',
        parametros : {titulo:'Descripcion',nombre:'descripcion',tipo:'area',eslabon:'area',usaToolTip:true}
]
```
**NOTA:** son considerados campos los objetos [radio], [comboBox], [campoDeTexto], [campoEdicion] y [saltoDeLinea]
###agregarCampo(campo,contenedor)
presenta el mismo funcionamiento que la función anterior solo que en vez de recibir un arreglo solo recibe un objeto
###asignarValores(registro,contenedor)
permite asignar los valores del Objeto(registro) a los **CampoEdicion** que conformen a otro Objeto(contenedor) que los tenga guardados en un arreglo llamados campos, por ejemplo: `contenedor.campos`
###modificar(contenedor)
permite activar y desactivar el estado 'edicion' de los **CampoEdicion** que conformen a un Objeto(contenedor) que los tenga guardados en un arreglo llamados campos, por ejemplo: `contenedor.campos`
###agregarToasts(atributos)
agrega un mensaje sencillo para mostrar solo poca información sin un titulo ni un cuerpo, sin utilizar el objeto **modalWindow**, y el objeto creador posee la siguiente estructura:
```javascript
{
    texto:'debe llenar el formulario para guardar',
    tipo: 'web-arriba-derecha-alto'
}
```
###crearCuadroDeCarga(info,contenedor)
haciendo uso del objeto cuadroDeCarga esta función crea un cuadro de carga con el objeto de creación(info) pasado como parámetro en el nodo DOM(contenedor) pasado junto con el objeto de creación y la retorna para su utilización. para mas información sobre el objeto cuadroDeCarga *[presione aquí]*.
**NOTA:** esta función se utiliza cuando se necesita pasar parámetros al callback al culminar la carga.
###iniciarCarga(info,callback)
esta función es muy parecida a la anterior solo que en vez de recibir el nodo DOM(contenedor) como segundo parámetro, este contenedor esta dentro del objeto creador(info) y en su lugar se encuentra el callback que se ejecutara al culminar dicha carga.
un ejemplo de objeto creador seria el siguiente:
```javascript
{
    nombre: 'cargaVentanaList',
    mensaje:'Buscando',
    contenedor:this.nodo,
}
```
**NOTA:** se utiliza cuando no se necesita pasar parametros al callback al culminar la carga
###agregarCuadroCarga(cuadroCarga)
simplemente agrega el objeto **cuadroDeCarga** pasado como parametro al arreglo `elementos.cuadroCarga`, mas no lo construye en la interfaz
###removerCuadroCarga(nombre)
simplemente remueve el objeto **cuadroDeCarga** pasado como parametro al arreglo `elementos.cuadroCarga`, mas no lo remueve en la interfaz
###buscarCuadroCarga(nombre)
busca y retorna un objeto **cuadroDeCarga** del arreglo `elementos.cuadroCarga` con el *nombre* pasado como paramentro
###agregarConstructor(objetoConstructor)
agrega el **Objeto(objetoConstructor)** al arreglo `this.elementos.constructores` para su utilizacion
###buscarConstructor(nombre)
retorna el constructor con el nombre(nombre) pasado como parametro para su utilizacion
###crearIcono(atributos)
crea y retorna un nodo `<i></i>` con las carateristicas pasadas como atributo a la funcion. la estructura del **objetoConstructor** del icono es la siguiente:
```javascript
{
  nombre:'error', //este es el nombre del icono que designara la imagen
  tamano: 48,     //tamano en pixeles del icono
  color: 'white', //color en nombre o hexadecimal
  inactivo: false,//si es inactivo se torna un poco gris
  tono: 'dark',   //puede ser dark, light o false
}
```
