Continuamos con el juego de Saber y Ganar que hemos visto en entradas anteriores, en este caso le daremos una vuelta a conocimientos aprendidos anteriormente y a la introduccion a los test de integracon en JavaScript con 
[Jest](https://facebook.github.io/jest/).
En este caso tenemos aplicado el **patrón módulo** y las funciones son privadas, la única función que es pública es la función _start()_, es bastante complicado poder testear un código implementado de esta manera en la que las funciones sean privadas, porque no son accesibles dentro de los test. Solo podemos ver el objeto _app_ que solo tiene una función _start()_.
Lo que si que podemos probar es la interfaz de usuario en estos casos, hay varias formas de hacerlo, en este caso  montamos con JS Dom que es lo que viene con Jest, cargamos la _template_ y en el _document_ cargamos el _html_, y a partir de ahí arrancamos la aplicación, en estos test estamos usando el Dom virtual que provee JS Dom, no usan un _browser_ de verdad, esto tiene pros y contras, uno de los pros es que los test son mas rápidos, porque no hay que cargar por ejemplo _chrome_ y uno de los contras es que al no seer del todo real puede haber cosas que no funcionen exactamente igual.

![](https://github.com/MartaAS/Aprendizaje/blob/master/1.png)

En este caso cuando carga mi test ya tengo que hacer algo que es asíncrono que es la carga de la plantilla, por eso las herramientas de test de ofrecen la capacidad de que tus test esperen, no queremos que se ejecute un bloque de _it_ cuando no tenemos la plantilla cargada, eso nos lo dan cuando a los _callback_ que le pasamos, por ejemplo en el _beforeEach_, en vez de pasarle una función sin más le pasamos un argumento (en este caso **done**), se espera hasta que tu invoques a ese argumento y a partir de ahí se ejecuta, en este caso si no ejecutamos done, a la hora de correr el test, va a tardar el tiempo que este configurado hasta darnos un error de que el programa esperaba que se ejecutara el _callback_ que le hemos pasado y no se le ha pasado, si no necesitamos que sea asíncrono no pondríamos ningún **done**, en el caso de la plantilla como también acepta un argumento, le pasamos **text**, que es donde asignaremos el valor del _inner.html_ y a partir de ahí echo a funcionar la aplicación.

Es recomendable, en algunos casos de test hacer pre condiciones, por ejemplo:

![](https://github.com/MartaAS/Aprendizaje/blob/master/2.png)

Tenemos los elementos que necesitamos para hacer el test y en el primer _expect_ ponemos la precondición de que cuando carga la página el **id** no es 3 y una vez que inicializamos el juego, tenemos el segundo _expect_ en el que esperamos que el **id** va a ser 3, de esta forma y poniendo esta precondición podemos ver que la web hace lo que esperamos tanto cuando arranca la pagina como cuando interactuamos con ella.


Hablamos de **legacy code** cuando el código que tenemos no tiene test.
