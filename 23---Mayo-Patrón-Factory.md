**# Patrón factory**

Hace unos días veíamos que era el **patrón modulo** y como lo podíamos implementar, hoy vamos a ver que es el **patrón factoría **en _JavaScript_ con la ayuda de unos ejemplos que he encontrado por internet y que me han ayudado bastante a entender el concepto.

Utilizaremos este patrón cuando queramos obtener diferentes objetos que implementan la misma interfaz, sin necesidad de saber que implementación específica tiene que instanciar.

![](https://github.com/MartaAS/Aprendizaje/blob/master/21.png)
![](https://github.com/MartaAS/Aprendizaje/blob/master/23.png)
![](https://github.com/MartaAS/Aprendizaje/blob/master/24.png)

En este código podemos ver la función _Fábrica_ que crea y devuelve un objeto pizza, el parámetro que recibe, llamado _tipo_, es el que valora que tipo de pizza queremos. En este caso se usa un **switch** para decidir que objeto es el que queremos instanciar (o en este caso, que función).
Una vez que pasa por ese **switch**, se aplican los atributos que todas las pizzas tienen en común, como la salsa, la masa y el queso.
Cada función para los diferentes tipos de pizza añaden el atributo ingrediente y ese valor depende del tipo de instancia.
Ahora solamente creamos un objeto llamado **fabriquita** y éste se le manda a llamar a su método llamado crear pizza con un parámetro para ver qué objeto se debe crear y almacenar en pizzas.

Esto simplemente es un ejemplo para poder entender un poquito mejor la programación orientada a objetos, evidentemente, como todo en esta vida, las cosas van mejorando (o no) y hoy en día podemos encontrar _frameworks_ o librerías como pueda ser **React** que es una librería para crear interfaces de usuario que se creó en 2013 en el seno de _Facebook_ y goza de buena salud en el ecosistema de _JavaScript_.
React permite crear interfaces componentizadas, con el podemos escribir vista y comportamiento juntos en lo que llamamos componentes que posteriormente podemos reutilizar, esto hace del código que sea mas rápido y mantenible.

Aqui dejo un [enlace ](https://reactjs.org/docs/hello-world.html) a la documentacion de React, no obstante, mas adelante hablaremos con detenimiento de React.




