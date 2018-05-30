# AJAX

**AJAX** lo vamos a utilizar para hacer peticiones al servidor que normalmente accedemos mediante una **API**, digamos que va a ser un enlace entre en _backEnd_ y el _frontEnd_. Haciendo peticiones **AJAX** vamos a poder acceder a los datos del servidor.

**AJAX** viene de _Asynchronous JavaScript And XML_ anteriormente el tipo de datos que devolvía era **XML**. En la actualidad devuelve otro tipo de datos como pueda ser en formato **JSON**. Como hemos visto en entradas anteriores, las peticiones a **AJAX** son asíncronas, ya que el código se ejecuta cuando sucede un evento.

Usaremos **XMLHttpRequest** para conectar con el servidor, es un objeto con el cual podemos hacer peticiones y recoger los datos que nos manda el servidor.

Iremos paso a paso para reconstruir una peticion:

1) comenzamos creando el objeto XMLHttpRequest.

**var request = new XMLHttpRequest();**
**request.open('GET', 'https://thecatapi.com/api/images/get?format=html');**

Usamos la palabra _new_ para crear un nuevo objeto que únicamente nos servirá para hacer una petición, en caso de querer hacer otra petición, tendremos que crear otro objeto. Este objeto lo metemos en la variable _request_.
Llamaremos al método open del objeto que hemos creado y le pasamos dos parametros GET y la URL donde realizaremos la petición, en este caso es una **API** que devuelve imágenes aleatorias de gatos, ¿a quien no le gustan los gatos? 
En la documentación del **API** vemos que al pasarle **?format=html** al final de la **URL**, el servidor nos va a devolver **HTML** directamente, un enlace **<a>** con una imagen de un gato en un **<img>**.

2) Registraremos un **callback** para el evento load que sucede cuando los datos del servidor están listos para usarse.

**request.addEventListener('load', showPicture);**
​
**function showImage() {**
  **var response = request.responseText;**
  **document.body.innerHTML = response;**
**}**

Definimos la función _showImage_ usando _addEventListener_ para que se ejecute con el evento load. La función _showPicture_ toma la respuesta del propio objeto de la petición con la propiedad _responseText_. Por tanto la variable response contendrá el **HTML** que nos ha enviado el servidor. Así que simplemente nos falta por meter ese HTML recibido del servidor como contenido del **body** de la página.

3) Enviar la petición con request.send.

**request.send();**
 
Podemos ver el ejemplo en este [enlace](https://codepen.io/MartaAS/pen/bKNgrm)

Ya hemos visto un ejemplo de una petición muy sencilla, pero... no siempre vamos a querer que los datos de respuesta sean directamente en código HTML que metemos directamente en nuestra página, el tipo de respuesta que veremos a continuación es en formato JSON, este tipo de datos será un objeto que tendrá propiedades.

En este caso es un ejemplo con imágenes de perros porque, los perros tampoco están mal!! Se puede ver en este [enlace](https://codepen.io/MartaAS/pen/BVyWBE?editors=0010)

Lo que varia con respecto al ejemplo de los gatos, evidentemente es la **URL** que ponemos en el open, otra de las cosas que ha cambiado es la función **callback** ya que en el caso de los gatos metíamos directamente las imágenes en el _body_ del **HTML** y en este caso la respuesta que obtenemos es de tipo **JSON**.
La respuesta que obtenemos la parseamos con **JSON.parse()**, esto quiere decir que la convertimos a un objeto para poder acceder a sus propiedades, en este caso accedemos a la propiedad _message_ que es donde encontramos la **URL** de la imagen que vamos a mostrar.

Existe un método que hace justo lo contrario que **JSON.parse** y es el método **JSON.stringify** que lo que hace es convertir un objeto en una cadena.

