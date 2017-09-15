# Arquitecto(UI)

este objeto se encarga de construir y almacenar todos los elementos que se utilicen dentro de la interfaz de usuario y presenta la siguiente estructura

```javascript
Arquitecto: {
  elementos: array,

    configure()
    clonarObjeto()
    juntarObjetos(obj1,obj2)
    crearVentanaModal(data)
    crearMensaje(mensaje)
    crearVerificacion(mensaje,funcion)
    crearVerificacionUsuario(mensaje,funcion)
    agregarVentana(ventana,contenedor)
    buscarVentana(nombre)
    quitarVentana(nombre)
    agregarToasts(atributos)
    crearCargaDefinida(atributos)
    crearCuadroDeCarga(info,contenedor)
    iniciarCarga(info,callback)
    agregarCuadroCarga(cuadroCarga)
    removerCuadroCarga(nombre)
    buscarCuadroCarga(nombre)
    crearIcono(atributos)

}
```
## Indice

[**Atributos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#atributos)
* [elementos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#elementos)

[**Métodos**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#metodos)
* Metodo General
  * [configure](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#configure)

* Manejo de objetos
  * [clonarObjeto](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#clonarobjetoobjeto)
  * [juntarObjetos](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#juntarObjetosobj1obj2)

* Manejo de fechas
  * [voltearFecha](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#voltearfechafecha)

* Manejo de Ventanas Modales
  * [crearVentanaModal](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearventanamodaldata)
  * [crearVerificacion](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearverificacionmensajefuncion)
  * [crearVerificacionUsuario](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearverificacionusuariomensajefuncion)
  * [crearMensaje](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearmensajemensaje)

* Manejo de ventanas
  * [agregarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarventanaventanacontenedor)
  * [buscarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarventananombre)
  * [quitarVentana](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#quitarventananombre)

* Manejo de Cuadros de carga
  * [crearCargaDefinida](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearcargadefinidainfo)
  * [crearCuadroDeCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearcuadrodecargainfocontenedor)
  * [iniciarCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#iniciarcargainfocallback)
  * [agregarCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarcuadrocargacuadrocarga)
  * [removerCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#removercuadrocarganombre)
  * [buscarCuadroCarga](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarcuadrocarganombre)

* Manejo de Constructores
  * [agregarConstructor](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregarconstructorobjetoconstructor)
  * [buscarConstructor](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#buscarconstructornombre)

* Metodos varios
  * [crearIcono](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#crearIconoatributos)
  * [agregarToasts](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Arquitecto#agregartoastsatributos)

## Atributos:
### elementos:
este atributo es de tipo Array o arreglo, que guarda todos los elementos de la interfaz gráfica activos de momento

## Metodos:
### configure():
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
### clonarObjeto(objeto):
esta funcion retorna un clon del objeto pasado como parametro, con la finalidad de que si modifican el objeto original no afecta al nuevo objeto, ni los cambios del nuevo afectaran al original. Recomendado cuando se vaya a utilizar un objeto **peticion** que provenga de otro, dado que la peticion original no se vea modificada por cambios en la nueva.
### juntarObjetos(obj1,obj2):
esta funcion permite juntar los atributos de objetos dentro de un objeto nuevo y lo retorna para su uso.
### crearVentanaModal(data)
esta función recibe la información que contendrá la ventana modal en forma de objeto y posteriormente la construye y guarda dicha instancia de del objeto modaWindow(ventana modal) dentro de su arreglo elementos.modalWindow.
para mas referencia sobre el objeto modalWindow y que parámetros recibe **[presione aquí]**

### crearMensaje(mensaje)
haciendo uso del objeto ventana modal, esta función crea una ventana modal sencilla en forma de mensaje, recibiendo un objeto como parametro con la siguiente estructura:
```javascript
{
    tipo: 'tipo de mensaje ya sea error, advertencia o informacion',
    cuerpo: 'el cuerpo del mensaje',
    titulo: 'texto de la cabecera del mensaje'
}
```
para mas referencia al objeto modalWindow **[presione aquí]**
### crearVerificacion(mensaje,funcion)
haciendo uso del objeto ventana modal, esta función crea una ventana modal sencilla en forma de mensaje de verificacion con 2 botones uno aceptar y uno cancelar, recibiendo un objeto mensaje como parametro con la siguiente estructura:
```javascript
{
    titulo: 'texto de la cabecera del mensaje'
    cuerpo: 'el cuerpo del mensaje'
}
```
y recibe otro parametro que est caso es una *funcion* que se ejecutara si el usuario presiona el boton aceptar
para mas referencia al objeto modalWindow **[presione aquí]**
### crearVerificacionUsuario(mensaje,funcion)
posee el mismo funcionamiento y recibe los mismo parametro que la funcion anterior solo que en este caso ademas pide la contraseña del usuario actual para poder completar la operacion.
### agregarVentana(ventana,contenedor)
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
### buscarVentana(nombre)
se le pasa como parámetro un **string** con el nombre de la ventana que estamos buscando, el cual fue definido dentro del objeto creador de la ventana cuando esta fue instanciada, y esta función nos retorna dicha ventana si la consigue y el valor **false** si no la consigue.
### quitarVentana(nombre)
 busca y remueve tanto de la interfaz como de el arreglo de `elementos.ventanas` la ventana con el nombre pasado como parámetro.
### crearCuadroDeCarga(info,contenedor)
haciendo uso del objeto cuadroDeCarga esta función crea un cuadro de carga con el objeto de creación(info) pasado como parámetro en el nodo DOM(contenedor) pasado junto con el objeto de creación y la retorna para su utilización. para mas información sobre el objeto cuadroDeCarga *[presione aquí]*.
**NOTA:** esta función se utiliza cuando se necesita pasar parámetros al callback al culminar la carga.
### crearCargaDefinida(info)
haciendo uso del objeto cuadroDeCarga esta función crea un cuadro de carga con el objeto de creación(info) pasado junto con el objeto de creación y la retorna para su utilización.  este cuadro estara cargando hasta que se le diga lo contrario, muy util cuando la carga es compuesta y no depende de una sola carga.
### iniciarCarga(info,callback)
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
### agregarCuadroCarga(cuadroCarga)
simplemente agrega el objeto **cuadroDeCarga** pasado como parametro al arreglo `elementos.cuadroCarga`, mas no lo construye en la interfaz
### removerCuadroCarga(nombre)
simplemente remueve el objeto **cuadroDeCarga** pasado como parametro al arreglo `elementos.cuadroCarga`, mas no lo remueve en la interfaz
### buscarCuadroCarga(nombre)
busca y retorna un objeto **cuadroDeCarga** del arreglo `elementos.cuadroCarga` con el *nombre* pasado como paramentro
### agregarConstructor(objetoConstructor)
agrega el **Objeto(objetoConstructor)** al arreglo `this.elementos.constructores` para su utilizacion
### buscarConstructor(nombre)
retorna el constructor con el nombre(nombre) pasado como parametro para su utilizacion
### crearIcono(atributos)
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
### agregarToasts(atributos)
agrega un mensaje sencillo para mostrar solo poca información sin un titulo ni un cuerpo, sin utilizar el objeto **modalWindow**, y el objeto creador posee la siguiente estructura:
```javascript
{
    texto:'debe llenar el formulario para guardar',
    tipo: 'web-arriba-derecha-alto'
}
```
