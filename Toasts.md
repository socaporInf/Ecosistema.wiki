# Toast
este objeto es un mensaje pequeño, que solo se utiliza para dar mensajes cortos, preferiblemente de cambios de estado
este objeto presenta la siguiente estructura:
```javascript
Toasts: {
  nodo: DOM,
  atributos: arreglo

    construirNodo()
}
```
##Atributos
###nodo:
este es el nodo DOM que se crea y contiene dicho objeto y el cual es colocado en la interfaz
###atributos:
el **objetoCosntructor** que se uso para crearlo
##Métodos
###construirNodo()
construye el nodo DOM de el objeto que agregara a la interfaz
##ObjetoConstructor
el objeto constructor para el Toast posee la siguiente estructura
```javascript
{
   texto: 'privilegio ya esta agregado',
   tipo: 'web-arriba-derecha-alto'
}
```
###texto:
el texto que se va mostrar en la interfaz
###tipo:
la clase css de su comportamiento de entrada y salida, por defecto existen 2 tipos:
1- web-arriba-derecha-alto
2- mobile

si no se le pasa ningun tipo toma el mobile por defecto