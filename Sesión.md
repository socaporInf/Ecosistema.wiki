# Sesion
encapsula todo el funcionamiento de sesión de usuario, guardando nombre de usuario, privilegios actuales, entre otros. Y ademas de eso los métodos necesarios para poder interactuar con dicha sesión.
este objeto presenta la siguiente estructura:
```javascript
Sesion: {
  //Atributos
  estado: string,
  nombre: string,
  priviliegios: array,
  arbol: Object(nodeTree),

  //Metodos:
    obtenerSesion() 
    cerrarSesion() 
    mostrarSesion()
    armarPrivilegios(privilegios) 
    buscarHijos(codigoPadre) 
    obtenerLlaves() 
}
```
##Atributos:
###estado:
**String** con el estado actual del objeto.
###nombre:
**String** con el nombre de usuario de dicha sesión.
###priviliegios: 
**Array** o arreglo con los privilegios que posee el usuario de la sesión activa.
###arbol:
**Objeto** que contiene todos los privilegios del usuario en sesión en forma de árbol
###llavesAcceso:
**Array** con los codigo de llaves de acceso que posee el usuario en sesion.
##Métodos
###obtenerSesion()
esta función dispara una petición al servidor y busca recuperar la sesión si es que existe alguna activa, en caso contrario lo redirecciona al indice, es decir lo saca del sistema.
###cerrarSesion() 
cierra la sesión tanto en el cliente como en el servidor.
###obtenerLlaves()
dispara una peticion al servidor con la finalidad de obtener las llaves de acceso del usuario en sesión y las guarda en el atributo `this.llavesAcceso`.
###mostrarSesion()
muestra por consola el nombre de usuario de la sesión y estado actual de la misma.
###armarPrivilegios(privilegios) 
recibe los privilegios del usuario en forma de **Array** lo transforma a un **Objeto** tipo arbol y lo guarda en `this.arbol`.
###buscarHijos(codigoPadre) 
función recursiva que arma el árbol de acceso.