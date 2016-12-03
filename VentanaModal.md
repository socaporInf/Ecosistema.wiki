# Ventana Modal
Este objeto permite la creacion de ventanas modales dentro de una interfaz, permitiendo de esta manera mostrar mensajes, crear formularios de busqueda, entre muchos otros usos que se le pueden dar.
Consta de 2 partes basicas: la capa exterior que opaca el contenido actual de la UI y una capa contenido donde se muestra la informacion deseada, estas partes se trataran mas a detalle en segmentos inferiores.
Este objeto **modalWindow** o ventana modal permite tener varias capas una sobre otra de ser necesario facilitando asi el flujo del usuario en la aplicacion web.
```javascript
modalWindow() : {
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
  //-------------------Fin CapaContenido-------------------------------------
	capaExterior(bloqueo){
		estado: String, nodo: DOM, tipo: String; bloqueo: Boolean

		construirNodo();
	}
	//-------------------Fin CapaExterior-------------------------------------
  estado: String, capas: Array

  arranque()
  agregarCapa(tipo,bloqueo)
  removerCapa()
  buscarCapa(nodo)
  buscarUltimaCapaContenido()
  existeExterior()
  obtenerUltimaCapa()
  manejoDeCapas()
  eliminarUltimaCapa()
}
```
