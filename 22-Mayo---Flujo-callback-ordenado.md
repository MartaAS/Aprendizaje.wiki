Primero hablaremos de la **asincronía**, es código que no tiene por que ejecutarse en orden incluso pueden ejecutarse varias cosas a la vez, dentro del _FrontEnd_, todo es síncrono excepto el **setTimeOut** y el **setInterval**, en este caso y por norma general se usan _callbacks_ y _promesas_, aunque siempre hay excepciones.

Con respecto a la **sincronía** podemos decir que es código que sigue un orden a la hora de ejecutarse, siguiendo unos pasos y sin solaparse las ejecuciones.

Dado este código en una de las explicaciones de hoy surgen varias dudas... ¿por qué devuelve estos valores?

Este código es un ejemplo de sincronía en la cual vemos como _Jest_ o _Jasmine_ entiende como y cuando tiene que ejecutar las funciones pasando callbacks. 

![](https://github.com/MartaAS/Aprendizaje/blob/master/4.png)

Pues bien, entendamos como funciona:

![](https://github.com/MartaAS/Aprendizaje/blob/master/flujo_callbacks_ordenado.png)

Comenzamos en la línea 1 hasta la 16 en la cual define la funcion **it**.
En la línea 19 ejecuta.
De la línea 19, va a la linea 2 hasta la 7 donde únicamente lee el código pero no ejecuta nada.
Vuelve a la 20 hasta la 22, ahi ya pintaria la variable x cuyo valor es 1 y manda ejecutar **doneCallback**. Vuelve a subir a la línea 2 en la que se encuentra la función y pintaría con el **console.log** el string _done_.
En la línea 3 sale del **try** y va a la línea 12 en la que a través de **console.log** pintaría **theSubject** que es el string _foo_.
En el **catch** no entra ya que no existe un error.

