# COMBINADORES

Los combinadores son funciones que devuelven otra función.
Vamos a poner en contexto, por ejemplo, cuando tenemos dos funciones que van a realizar la misma acción, es decir, vamos a tener código duplicado, pero además estas dos funciones, cada una va a realizar una cosa diferente, lo que podemos hacer es crear una función en la que ejecutar el código duplicado y mantenemos las otras dos funciones para que ejecuten la parte diferente, ¿demasiado lioso? no os preocupéis, con el siguiente ejemplo se entenderá a la perfección:
![](https://github.com/MartaAS/Aprendizaje/blob/master/26-04%20carlos%20combinator.png)

Tenemos la función **uno ** y **dos** en las cuales la parte común de ambas serian los _console.log_ y la parte diferente es que cada función ejecuta una operación matemática, pues bien, lo que hacemos, sería crear la función **combinator** que es la que se va a encargar de la parte común, después las funciones **uno** y **dos** realizarían cada una su operación, en este caso una suma.
A la función **combinator** le vamos a pasar como argumento la parte diferente que queremos que se ejecute.