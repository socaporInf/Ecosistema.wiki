# Formulario
este objeto encapsula la construccion e intereccion de un formulario, ya sea unico o embebido dentro de otro formulario. este objeto presenta la siguiente estructura:
```javascript
{
    this.campos = [];
    this.plano = Object;
    this.tipo = String;
    this.nodo = DOM;
    this.registroId = String;
    this.registroAct= Object;

    Metodos:
        agregarCampos(campos)
        agregarCampo(campo)
        buscarCampo(nombre)
        asignarValores(registro)
        captarValores()
        validar()
        habilitar()
        deshabilitar()
        construirNodo()
}
```
## Atributos
### campos
un arreglo con todos los campos añadidos al formulario.
### plano
objeto constructor de entidad que el objeto usa para su construccion.
### nodo
nodo DOM del la interfaz
### registroId
ID o coidgo del registro activo o del que se le asigne.
### registroAct
Objeto con el registro que se encuentra en este momento activo en el formulario
## Metodos
### agregarCampos(campos)
permite agregar un arreglo(campos) de valores con la siguiente estructura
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
**NOTA:** son considerados campos los objetos [radio], [comboBox], [campoDeTexto], [campoBusqueda] , [saltoDeLinea] y [campoIdentificacion]
### agregarCampo(campo)
presenta el mismo funcionamiento que la función anterior solo que en vez de recibir un arreglo solo recibe un objeto
### buscarCampo(nombre)
retorna el campo con el nombre especificado
### asignarValores(registro)
permite asignar los valores del Objeto(registro) a los **Campos** que conformen al formulario.
### captarValores()
retorna todos los valores de los campos que conforman el formulario en forma de objeto presentando la sigueinte estructura:
```javascript
{
    "nombreCamp1":"valorCamp1",
    "nombreCamp2":"valorCamp2",
    "nombreCamp3":"valorCamp3"
}
```
### validar()
recorre todos los campos del formulario y revisa si cumplen con los valores validos para dichos campos, retornando `true` si esta validad y `false` si no cumplen con la validacion
### habilitar()
habilita los campos del formulario
### deshabilitar()
deshabilita los campos del formilario
## Objeto constructor
```javascript
{
    contenedor: nodo, //nodo DOM donde sera colocado
    plano: UI.buscarConstructor('entidad'), //constructor de una entidad en especifico
    tipo:"modificar", // operacion a realizar
    registroAct: atributos.registro //objeto con valores de los campos
}
```
### contenedor
nodo **DOM** en el cual sera colocado dicho formulario
### plano
en este atributo se coloca el objeto constructor de entidad, el cual tiene atributos como campo, modulo, titulo(para mas informacion leer [Manual Para Uso de constructores](https://github.com/vleon-socaportuguesa/Ecosistema/wiki/Uso-de-constructores)) entre otros.
### tipo
operacion que se va a realizar con dicho formulario, ciertas operaciones tienen comportamientos predefinidos, como es el caso del modificar, que cuando se le pasa ademas de este tipo un atributo llamado `registroAct` este le asigna los valores y lo deshabilita
para su posterior modificacion.
### registroAct
objeto que guardas los valores de los campos del formulario usando la siguiente estructura:
```javascript
{
    "nombreCamp1":"valorCamp1",
    "nombreCamp2":"valorCamp2",
    "nombreCamp3":"valorCamp3"
}
```
este objeto podra ser posteriormente accedido colocando `formulario.registroAct`.
## Utilizacion del objeto
existen varias maneras de usar este objeto, unas de las mas sencilla es dentro de los objetos [ventana] y [ventanaModal],
escribiendolo de la siguiente manera:
### Ventana
```javascript
//registro
var registro: {
    "nombre":"ventana",
    "descripcion":"esta es una ventana"
}
//ventana
    //en la creacion de una nueva ventana
    var ventana = UI.agregarVentana({
        titulo:{
            html: 'formulario'
        },
        sectores:[
            {
                nombre: 'formulario', //puede ser lo que sea
                formulario: UI.buscarConstructor('entidad'), //objeto constructor
                tipo: 'modificar', //operacion a realizar,
                //en caso de que se necesite el comportamiento basico de modificar
                registro: registro, //registro activo para el formulario
            }
        ]
    });
    //agregando el sector a una ventana ya creada
    ventana.agregarSector({
        nombre:'formulario nuevo',//el nombre que desees
        formulario: UI.buscarConstructor('entidad'),
        //tambien se le puede agregar el founcionamiento
        //de modificar con las 2 condiciones
        tipo:'nuevo'
    })
```
### ventanaModal
```javascript
//registro
var registro: {
    "nombre":"ventana",
    "descripcion":"esta es una ventana"
}
//ventanaModal
    //en la creacion de una nueva ventana
    var ventana = UI.crearVentanModal({
        cabecera:{
            html: 'formulario'
        },
        cuerpo:{
            formulario: UI.buscarConstructor('entidad'), //objeto constructor
            tipo: 'modificar', //operacion a realizar,
            //en caso de que se necesite el comportamiento basico de modificar
            registroAct: registro, //registro activo para el formulario
        },
        pie:{
            html:   '<section modalButtons>'+
            '<button type="button" class="icon icon-guardar-indigo-32"> </button>'+
            '<button type="button" class="icon icon-cerrar-rojo-32"> </button>'+
            '</section>'
        }
    });
    /
```
como se puede observar el funcionamiento es muy parecido. algo que hay que tomar en cuenta es que el objeto formulario no posee un titulo, este se debe añadir de otras maneras como se observan en los ejemplos.
