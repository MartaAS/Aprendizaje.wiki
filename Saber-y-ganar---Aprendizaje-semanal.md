# Aprendizaje semanal

En esta semana se propuso hacer un juego de preguntas en el cual dependiendo del tiempo de reacción del usuario a la hora de responder a las preguntas, la puntuación varia y al finalizar el juego te devuelve la puntuación total.

Este ejercicio se ha hecho con pair programming, una técnica de trabajo en pares que a mi personalmente me gusta mucho ya que cada poco tiempo nos turnamos para ser el controlador y el navegador, de forma que mientras uno va pensando como aplicar el código, el otro hace de mano ejecutora. Encuentro muchas ventajas con esta técnica y es que cuando te quedas atascado, puedes cambiar los roles, el flujo de trabajo es constante, aprendes mas ya que el código lo tienes que explicar o el por que piensas que así es mejor, etc.

Comenzamos a picar un código inicial que no tiene nada que ver con el código final, ya que refactorizamos cada pequeña parte de nuestro código para que fuera lo mas claro posible, con las menos dependencias posibles, con las variables globales necesarias, y aplicamos el patrón modulo.

Refactorizar de esta manera no lo había hecho nunca, y aunque acostumbrada a tener una función que hiciera varias coas, como por ejemplo pintar en el dom y analizar los datos, una vez visto el código refactorizado, es mas fácil de entender y es mas mantenible.

Voy a dejar un ejemplo del codigo ya frefactorizado:

![](https://github.com/MartaAS/Aprendizaje/blob/master/refactor%20saber%20y%20gamar.png)

En este código podemos ver lo que comentaba anteriormente, es un código limpio, en el que las funciones hacen una única cosa, sin depender o saber lo que hacen otras funciones, cada evaluación de los datos se extrae a una función independiente que se ejecutara cuando sea necesario.

Veo super importante el uso del patrón modulo en el cual tenemos una función que engloba al resto de código, para no tener funciones o variables globales, que puedan hacer que el código se rompa con mas facilidad.

La verdad es que al hacer este ejercicio hemos aplicado muchos de los conocimientos que nos han ido contando en estos días, como por ejemplo una de las anteriores entradas sobre los principios de diseño.