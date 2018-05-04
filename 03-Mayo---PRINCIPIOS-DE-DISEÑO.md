**# PRINCIPIOS DE DISEÑO**

Durante la sesión de hoy hemos visto principios de diseño y quiero compartir algunos términos y ejemplos.

* Lo más importante es escribir código que los demás puedan leer y entender y que el código sea mantenible.

* Tenemos que pensar en que el código muchas veces cuando llega a producción y empieza a usarse el programa, con 
     el tiempo seguro que se tiene que cambiar, por eso hay que pensar en principios de diseño:
    -Hablamos de código rígido cuando al cambiar una parte del código hace efecto dominó.
    -Hablamos de código frágil cuando se rompen otras artes del código que aparentemente no tienen nada que ver.
     Estos dos términos van un poco ligados el uno al otro.
    -Que el código no se puede reutilizar, por ejemplo, empezamos en un proyecto y no entendemos el código que 
     antes habían hecho y lo que hacemos es meter mil 'if' para poder implementar nuestra parte, así nos 
     quedaría un código sucio y poco reutilizable.
* Para que el código sea mantenible son muy importantes las dependencias, es decir funciones por ejemplo que 
  dependen de otras funciones, por eso es recomendable hacer funciones puras.

* Principios:
  -Que nuestro código no de sorpresas, es decir, que diga lo que realmente hace. Por ejemplo, si tenemos una 
   función que se llama suma, que realmente sume, los argumentos y las variables tienen que tener nombres que 
   representen muy bien lo que hacen o lo que son.
   Intentar que solo hagan una tarea con su nombre bien dado, que su nombre indica que hace y no como lo hace.
   Que solo hay una razón para cambiar un bloque de código.
  -Open / Close: abierto a extensión, al cambio, debemos preparar un "enganche" para cambiar desde "fuera".
  -Copy-Paste: es menos malo que haya código duplicado a tener nombres mal dados o código difícil de entender.

* Hay que programar como si fueran cajas negras, conocer solo la interfaz publica, es decir, sin saber como 
  funcionan otras funciones por dentro, que sean privadas.
  Por ejemplo si ayer programamos una función y hoy tienes que revisar el código de dentro de la función y no lo 
  entendemos, quiere decir que no tiene una buena estructura ni nombrado.
* Se llama acoplamiento al grado en que depende por ejemplo una función de otras cosas. No podemos evitar en 
  muchos casos que haya funciones que dependan de otras, pero hay que procurar que haya acoplamiento de la menor 
  forma posible.
* Se llama cohesión al código que se entiende bien y puede ser reutilizable, es decir, es coherente.
  Esta todo unido, no en partes diferentes.

1.Decimos que es de **alto nivel** cuando es mas cercano a las personas.

2.en cambio, cuando es mas cercano a las maquinas hablamos de **bajo nivel**.

En muchas ocasiones no pensamos en todas estas cosas, si no que programamos, programamos y programamos sin ser conscientes de la importancia de todo esto, todos nos podemos encontrar con un código "sucio" y mal estructurado, tenemos que ser solidarios con los demás y con nosotros mismos ;)
 

