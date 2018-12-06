En este espacio vamos a aprender como crear un troyano indetectable con el método Hexing. En el primer paso procederemos a crear un server(Troyano) con cybergate, una herramienta muy sencilla de utilizar, el cual utilizaremos para crear nuestro troyano.

1. Creación del Server.

El primer paso será abrir Cybergate recomiendo utilizar la versión V3.4.2 aunque en las capturas sea la más antigua ya que el funcionamiento es mejor, dejaré las dos para que podáis elegir cual usar.

![](https://i.ibb.co/LtTNzrS/cybergate.png)

Una vez abierto, entraremos en 'Control Center' y pondremos el cybergate en funcionamiento haciendo click en 'START'.

![](https://i.ibb.co/MCVQ5Wv/troyano2.png) 

Cuando Cybergate esté en funcionamiento procederemos a crear nuestro server. Dentro de 'Control Center' encontramos una pestaña con el nombre 'Builer' Vemos que dentro de este hay un opción llamada 'Create Server' con esto procedemos a crear el Troyano que se conectará remotamente a nuestro receptor Cybergate.

![](https://i.ibb.co/HPLwH7r/builder.png)

Al clicar en 'Create Server' entramos en la creación de un usuario, este usuario servirá para tener guardada la creación de nuestro server, es decir, si yo he creado anteriormente un Troyano llamado 'Kairos' tendré guardada la configuración de este mismo. Ponemos nombre a nuestro troyano y clicamos en 'OK'.

![](https://i.ibb.co/QX474jj/kairos.png)

Vemos que el 'Usuario' está creado, ahora solo tendremos que empezar a crear el troyano, clicamos en nuestro Usuario y después clicamos en forward para proeder a crear el Servidor.

![](https://i.ibb.co/n0pLVSG/forward.png)

El próximo paso será establecer una dirección IP y un puerto de conexión, primero de todo clicamos en 'Add' y dejamos la IP '127.0.0.1', después de esto seleccionamos un puerto, en mi caso he seleccionado el puerto 6667, pero servirá cualquier puerto que no esté en funcionamiento. También es importante seleccionar una contraseña o dejarla por defecto.

![](https://i.ibb.co/VwmFHsQ/dns-and-port-conection.png)

En este momentos tenemos la Ip seleccionada y el puerto, ahora procedemos a configurar la instalación del troyano, para ello, clicamos sobre la pestaña 'Installation', en este paso deberemos seleccionar en primer lugar la instalación para 'Windows' una vez seleccionado el sistema operativo al que queremos atacar, borramos el apartado llamado 'directory'. Una vez configurado esto, podemos hacer el troyano persistente si queremos, esto significaría que cada vez que la víctima encendiera el Pc nos aparecería como conectado, nosotros para esta práctica no vamos a seleccionarlo, pero si quisiéramos solo tendríamos que clicar sobre las cajas que marcaré con un circulo azul, la configuración de instalación debería quedar como en la imagen.

![](https://i.ibb.co/hDSkC7j/installation.png)

La siguiente pestaña es 'Message' en esta pestaña podemos customizar un mensaje que aparecerá cuando ejecutemos el troyano, En esta práctica no vamos a poner ningún mensaje ya que cuanto menos sepa la supuesta víctima de la existencia del malware mejor.

![](https://i.ibb.co/Vm3HKdh/message.png)

Uno de los últimos pasos es seleccionar si queremos que nuestro malware tenga un keylogger, la función del keylogger es guardar las pulsaciones en el teclado del equipo infectado, en nuestro caso lo dejaremos como está.

![](https://i.ibb.co/hMc0Wsp/keylogger.png)

Cambiamos a la pestaña 'Anti-Debug', Esta paso tiene la funcionalidad de cancelar la ejecución del Troyano si en el equipo de la supuesta "victima" encontrara una de las siguientes configuraciones, para realizar esta practica cancelamos todos presionando sobre la pestaña 'uncheck all'.

![](https://i.ibb.co/ncbmFKz/debug.png)

En la última pestaña solamente tendremos que presionar sobre 'create server' y elegir un sitio donde guardar nuestro troyano, con esto damos por finalizada la parte de creación del server.

![](https://i.ibb.co/s6P4YMh/server.png)

2.Fase de encriptado.

La fase de encryptado se utiliza para hacer el troyano indetectable, o al menos reducir el número de antivirus que lo cacen. En esta fase utilizaremos 'Blackbinder' hay más tipos de crypters, por lo general, los antivirus tienen registrados todos los crypters que son free, dificultando mucho el poder crear un troyano indetectable con uno de estos crypters. Lo más recomendable es comprar un crypter único en internet, al ser los únicos usando ese crypter, será mucho más difícil que un antivirus pueda cazarlo, de todas maneras vamos a continuar la práctica con un crypter free intentado hacerlo lo más indetectable posible.

Como hemos dicho anteriormente continuamos ejecutando el crypter 'Blackblinder'.

![](https://i.ibb.co/GFk3F48/blackb.png)

Una vez ejecutado tenemos que encryptar el server, para ello clicamos en el boton con el signo de la suma, después buscamos nuestro server.

![](https://i.ibb.co/zXZ0Z9z/buscar-blackb.png)

Cuando nuestro server esté seleccionado, solo tenemos que encryptarlo y buscarle una ruta, clicamos en el último cuadrado pequeño de la derecha que tiene forma de una archivo .zip, acto seguido buscamos una ruta para el archivo.

![](https://i.ibb.co/sQHbJvQ/cryptado.png)

Guardado nuestro programa, es hora de probar su funcionamiento para ver si continua funcionando todo perfectamente, el troyano encryptado lo he llamo 'secry' así que voy a probar su funcionamiento solo para asegurar que funciona correctamente, de funcionar, habremos acabado la fase de encryptación.

![](https://i.ibb.co/s6VHycN/funciona.png)

Podemos observar que hemos creado conexión eso significa que nuestro troyano funcionam, ahora es momento de pasar a la próxima fase.

3.Edición Hexadecimal

En este momento tenemos el servidor creado, encryptado y funcionando perfectamente, así que, es hora de empezar a editar el código una vez encryptado para quitar firmas que puedan ser cazadas por el antivirus. Para esto, necesitamos utilizar un anotador encryptado con el mismo programa que hemos usado para encryptar nuestro servidor, Hacemos esto porque si cada vez que probamos a quitar un trozo de código hexadecimal ejecutáramos el troyano, podría causar daños en nuestro equipo, es por eso que vamos a utilizar un anotador para no causar estos daños. En la práctica yo voy a usar el anotador HxC pero cualquier otro sería válido.

Empezamos encryptando el anotador con 'Blackblinder', para esto es necesario que se repita el procedimiento seguido con el servidor encryptado previamente.

![](https://i.ibb.co/s6VHycN/funciona.png)

Personalmente el procedimiento que he usado es crear una carpeta llamada ofset, para poder guardar ahí las pruebas y probar su funcionamiento. Cuando tengamos el anotador encryptado, solo tendremos que proabr su funcionamiento ejecutandolo. Al ejecutarlo nos sale la opción de anotar, esto crea un archivo .txt en su interior, cada vez que presionas en anotar, este guarda el nombre del archivo que ha anotado para que sea más fácil llevar la cuenta.

![](https://i.ibb.co/JzqCs3M/anotador.png)

Ya tenemos el anotador preparado para hacer las pruebas, ahora es momento de abrir el anotador encryptado con 'Hex editor' o un editor hexadecimal lo que cada uno prefiera.

![](https://i.ibb.co/R97dnWs/hex-editor.png)

El proceso para hacer el troyano indetectable se basa en seleccionar palabras sueltas, o letras e ir rellenando con puntos, para ir quitando trazas que el antivirus pudiera cazar. por ejemplo en el primer intento vamos a quitar la palabra DOS que vemos en el principio y probamos que pasa. Seleccionamos el texto que deseamos quitar, hacemos click derecho, seleccionamos 'fill' y solamente tendremos que presionar en 'OK'.

![](https://i.ibb.co/M9sXRR3/fill.png)

Al editar este trozo de código, no sabremos si el anotador funcionara correctamente, lo que debemos hacer es guardar el archivo como .exe, en este caso lo llamaremos ofset2, una vez guardado solo tendremos que intentar ejecutarlo para comprobar su funcionamiento.

![](https://i.ibb.co/cNr7Yzt/ofset2.png)

Podemos observar que se ejecuta correctamente, ahora solo habría que ir quitando código hasta que viéramos que cada vez lo detectan menos antivirus, en el caso de que el anotador encryptado no se ejecutara, solo habría que volver al anterior anotador que tenemos, por ejemplo, si el 'ofset2' no hubiera funcionado, lo que tendría que hacer es volver al archivo 'ofset' una vez en el otro archivo borraría el archivo 'ofset2' e intentaría quitar una linea de código distinta.

Esto es toda la explicación, espero que os haya gustado, y que le deis utilidad. El uso de estos conocimientos quedan a responsabilidad de quien los use, todo esto que muestro aquí lo hago con un fin educativo, espero que la conciencia supere la ambición a la hora de usar esto y que sea todo por aprender y conocer más sobre el mundo del hacking. Muchas grácias, un saludo.




