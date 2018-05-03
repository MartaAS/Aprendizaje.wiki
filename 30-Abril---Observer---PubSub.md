# Manejando eventos

Primero, ¿qué son los eventos?
Los eventos los utilizamos para que se nos avise de un suceso en un momento que no sabemos cual va a ser, por ejemplo, tenemos una aplicacion en la que llevamos la cuenta del dinero que metemos en una hucha virtual a traves de un boton, queremos que cuando llegue a 100 euros, la aplicacion nos de un aviso, en este caso se usaria un evento, por ejemplo [addEventListener](https://developer.mozilla.org/es/docs/Web/API/EventTarget/addEventListener)


Existen varios tipos a tener en cuenta para el uso de los eventos:

 ** DOM Level 0**: solo permite manejar un evento, en el momento que ponemos un segundo evento, se solaparían y el primero que hemos puesto quedaría inutilizado.
Por ejemplo tenemos [window.onload](https://developer.mozilla.org/es/docs/Web/API/GlobalEventHandlers/onload) o [window.onerror](https://developer.mozilla.org/es/docs/Web/API/GlobalEventHandlers/onerror)
 **Observer**: tenemos la posibilidad de manejar mas de un evento, por ejemplo:

![](https://github.com/MartaAS/Aprendizaje/blob/master/observer-wiki30-04.png)
![](https://github.com/MartaAS/Aprendizaje/blob/master/observerwiki30-04.png)

 Este código es un ejemplo parecido al de la hucha, pero en este caso queremos que se nos avise cuando el 
 deposito haya llegado a su capacidad maxima, tenemos dos addEventListener , los cuales podemos manejar como 
 vemos en el ejemplo, cada uno va a mostrar su console.log correspondiente.

**PubSub**: No tenemos por que saber necesariamente de donde viene el evento, digamos que se usa un 
 intermediario para comunicar información de un componente a otro sin necesidad de que estos sepan de la 
 identidad del otro

Aquí dejo un esquema mas visual para entender mejor lo anterior

![](https://github.com/MartaAS/Aprendizaje/blob/master/iiiiiiii.png)

 

