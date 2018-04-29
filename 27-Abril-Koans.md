# Koans
Durante la sesión de hoy se nos propone hacer Koans, pero... ¿Qué es esto?
Los Koans son una serie de test divididos en 'its' y 'describes' según la temática, por ejemplo, diferencias entre usar variables globales o locales, entender el comportamiento de funciones dentro de funciones que a su vez están dentro de otra función, etc...

Con estos ejercicios vamos a comprender mejor el comportamiento de JavaScript ya que son partes pequeñas de código aislado en las que podemos cambiar valores y parametros para comprenderlo mejor.

Por ejemplo, tenemos este código:

![](https://github.com/MartaAS/Aprendizaje/blob/master/koans%20ejemplo.png)

En el primer it esta realizando una comparación entre valores de **tipo number** y de **tipo string**, en el primer **expect**: al no ser una comparación estricta javascript entiende que 1 _(tipo number)_ es igual a "1"_(tipo string)_ ya que no compara el tipo de estos valores, en el segundo expect nos dicen que 1 _(tipo number)_ es diferente de "1" _(tipo string)_, usaríamos el matcher **toBeFalsy()** ya que tampoco es una comparación estricta.

En el segundo it entraríamos a comparar el tipo, con lo cual en el primer expect, 1 _(tipo number)_ si es diferente de "1" _(tipo string)_ y que usamos === para hacer la comparación.
En el segundo expect la comparación que se nos hace es 1 !== "1" en este caso usamos el matcher **toBeTruthy()** por el tipo de cada valor que se compara.

Estos son unos de los tantos ejemplos que tienen los Koans que hemos hecho durante la sesión de hoy, a mi me han servido de mucho para entender un poquito mas a fondo y poco a poco la importancia de hacer test.

Os dejo alguno de los matchers de Jasmine que podéis usar para hacer test:
**toEqual**: es igual a algo.
**toBe**: es y es como algo
**toBeTruthy**: es verdadero (truthy)
**toBeFalsy**: es falso (falsy)
**toContain**: contiene algo
**toBeDefined**: está definido
**toBeUndefined**: es undefined
**toBeNul**: es nulo
**toBeNaN**: no es un número
**toBeGreaterThan**: es mayor que algo
**toBeLessThan**: es menor que algo
**toBeCloseTo**: un número se aproxima a algo cuando se redondea
**toMatch**: se encuentra la expresión regular
**toThrow**: se espera que dé una excepción
Y, además, con el **not**, se puede negar todo lo anterior.



