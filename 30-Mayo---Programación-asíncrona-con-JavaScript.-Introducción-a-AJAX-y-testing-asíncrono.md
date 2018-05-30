# PROGRAMACIÓN ASÍNCRONA CON JAVASCRIPT, INTRODUCCIÓN A AJAX Y TESTING ASÍNCRONO.

Cuando hacemos peticiones al servidor se suelen utilizar las peticiones a **AJAX** (aunque también tenemos la promesas que veremos mas adelante), estas llamadas producen cierta asincronía en la ejecución del código ya que cuando hacemos la petición el navegador no se queda parado esperando la respuesta, si no que continua trabajando y se abre un nuevo flujo de trabajo.

Si necesitamos correr código asíncrono necesitamos **callbacks**, que como ya hemos visto anteriormente, son funciones que pasamos como parámetro a otras funciones, pero es importante saber que _aun que haya **callbacks** no quiere decir que haya asincronía._
En la sesión de hoy, hablando sobre la asincronía, surge una duda sobre que es el código concurrente, pues bien, el código concurrente es cuando dos bloques de código o dos flujos de ejecución están ejecutándose al mismo tiempo. Importante decir que _si tenemos un código concurrente siempre es asíncrono, pero si tenemos un código asíncrono puede o no ser concurrente._

A continuación vamos a ver las peticiones a una API del servidor que lo que nos va a devolver es un **JSON**.

![](https://github.com/MartaAS/Aprendizaje/blob/master/peticion%20ajax%20api.png)

Este ejemplo esta hecho con un _end point_, que es una **URL** a la que tu puedes acceder con algunos de los verbos o métodos de **http** y nos devuelve como decíamos un **JSON**, en el caso de _express_ que es la herramienta que estamos utilizando, simplemente es una ruta en la que es muy común nombrarla como /api/... y versionarla para tener constancia a la hora de consumir la api, por ejemplo si un cliente esta usando la v.3 que no se rompa todo.

En este caso vemos que se accede a una serie de datos que se guardan en la variable _questions_, le indicamos que la respuesta es de tipo **JSON** y la estamos enviando, el **JSON.stingify** lo que hace es que coge un objeto de JS y lo convierte en **JSON**, que es un _string_ que representa ese objeto.

Cuando en el navegador ponemos una URL sin mas lo que estamos haciendo es un _get_, siempre que tengamos una API que acepte _get_, podemos poner la URL en el navegador para acceder a la API y ver que es lo que contiene y comprobar que el _end point_ esta funcionando correctamente.
Al poner la URL en el navegador podemos pasarle parámetros (es lo que llamamos _query string_) para pasarle estos parámetros lo que hacemos es poner la URL, después ?, ponemos una variable = valor y lo separamos con ampersand.

![](https://github.com/MartaAS/Aprendizaje/blob/master/url%20navegador%20ajax.png)

Vamos a ver un ejemplo de petición a **AJAX**:

![](https://github.com/MartaAS/Aprendizaje/blob/master/peticion%20ajax.png)

Hoy en día lo mas común es que se **JSON** lo que se envía y lo que se recibe.
tenemos la función _listener_ en la cual únicamente decimos que por _console.log_ nos pinte la respuesta.
Tenemos la variable _request_ que es un objeto que es parte de la API que e da el navegador .
Y hacemos un _open_.
En el momento que hacemos el _send()_ es cuando nos trae los datos.
Esta sería una forma básica de hacer una petición _get_ a un _backend_ y leer un **JSON** y obtenerlo, es una petición de bajo nivel.

Tenemos la posibilidad de configurar los datos de la petición y poner información adicional, por ejemplo con _setHeader_, lo pondríamos entre el _open_ y el _send_.
