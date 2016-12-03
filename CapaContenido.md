la capa contenido es el objeto que encapsula todo el funcionamiento de la capa donde se muestra la informacion en una [**Ventana Modal**](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/VentanaModal) y esta posee la siguiente estructura:
```javascript
capaContenido() : {
  //Partes
  Cabecera(contenido) : {
    estado: String, nodo: DOM, clases: Array,

    construirNodo()
    manejarContenido(contenido)
    agregarTipo(tipo)
    revisarTipos()
    agregarBotonCerrar()
  }
  Cuerpo(contenido) : {
    estado: String, nodo: DOM, clases: Array,

    construirNodo()
    manejarContenido(contenido)
    agregarCampos(campos)
    agregarCampo(campo)
  }
  Pie(contenido) : {
    estado: String, nodo: DOM, clases: Array,

    construirNodo()
    manejarContenido(contenido)
    desaparecer()
  }
  // fin partes
  estado: String, partes: Array,  nodo: DOM, tipo:String

  construirNodo()
  agregarParte(parte,contenido)
  removerParte(parte)
  dibujarUI(data)
  convertirEnFormulario(formulario)
  convertirEnMensaje(mensaje)
}
```
# Partes:

## Cabecera
la parte superior de la **capaContenido**, aqui es donde se muestra el titulo y trae por defecto dependiendo del tipo(ERROR, ADVERTENCIA, INFORMACION) un icono que se agrega para darle un poco mas de inpacto a dicho contenido.

Posee 3 atributos basicos: *estado* con el estado actual del objeto, el *nodo* DOM del objeto y un arreglo de las *clases* que se aplican al DOM.

### Metodos:
***construirNodo***: este metodo como su nombre lo dice construye el DOM del objeto.

***manejarContenido***: esta funcion recive el parametro contenido y lo parsea de manera que de poder utiizarlo y de contener un html en el contenido.

***agregarTipo***: verifica el tipo y agrega el icono correspondiente en la interfaz.

***revisarTipos***: revisa si posee un tipo asignado y de ser asi elimina el icono del mismo limpiando la interfaz para un nuevo uso.

***agregarBotonCerrar***: agrega un boton cerrar en la parte derecha de la interfaz
## Cuerpo:
El cuerpo de la capa, donde se coloca el grueso del contenido a mostrar, esta ubicado en la parte central de misma.
### Metodos:
***construirNodo***: este metodo como su nombre lo dice construye el DOM del objeto.

***manejarContenido***: esta funcion recive el parametro contenido y lo parsea de manera que de poder utiizarlo y de contener un html en el contenido.

***agregarCampos***: recive un arreglo con objetos de tipo campos y los agrega a la interfaz dentro de el.

***agregarCampo***: recive un objeto campo y lo agrega a la interfaz

## Pie:
La parte inferior de la capa mayormente utilizada para colocar botonera, esta si se coloca entre su atributos **clases** la cadena 'botonera' todos los *button* toman la forma del botones clasicos de la libreria.
### Metodos:
***construirNodo***: este metodo como su nombre lo dice construye el DOM del objeto.

***manejarContenido***: esta funcion recive el parametro contenido y lo parsea de manera que de poder utiizarlo y de contener un html en el contenido.

***desaparecer***: desaparece y elimina este objeto de la interfaz con una transicion amigable.

# Atributos:
***Estado:***estado actual del objeto en una cadena **String**.

***Partes:*** **Array** que contiene las 3 partes que conforman la capa.

***Nodo:***nodo **DOM** de la capa general.

***Tipo:*** **String** especificando que contenido y no exterior.

# Metodos:
## agregarParte(parte,contenido)
metodo que se encarga de agregar la **parte** especificada como parametro colocandole como **contenido** el objeto especificado como segundo parametro.
## removerParte(parte)
remueve la **parte** especificada como *String* en el primer parametro.
## dibujarUI(data)
metodo encargado del parseado del ***objeto construcctor*** y de la creacion general de la UI del objeto.
## convertirEnMensaje(mensaje)
esta funcion recive un objeto mensaje con la siguiente estructura:
```javascript
var mensaje = {
  titulo: 'Validar Datos',
  cuerpo: '¿Realmente desea validar los datos del dia '+fechadia+'?'+
          '<br>Estos datos seran importados a la base datos y estaran disponibles para su utilizacion'
};
```
convirtiendo una capa contenido completa sin importar su contenido en el mensaje que se paso como parametro.
## convertirEnFormulario(formulario)
recive como parametro un onjeto con la sigueinte estructura:
```javascript
{
  cabecera:{
    html: 'Nuevo '+UI.buscarConstructor('campo').titulo+' Restringido para '+nodo.getAttribute('titulo')
  },
  cuerpo:{
    formulario: constructor ,
    tipo: 'nuevo'
  },
  pie:{
    html: '<section modalButtons>'+
          '<button type="button" class="icon-guardar-indigo-32"> </button>'+
          '<button type="button" class="icon-cerrar-rojo-32"> </button>'+
        '</section>'
  }
}
```
convirtiendo la capa en el ojeto pasado como parametro
