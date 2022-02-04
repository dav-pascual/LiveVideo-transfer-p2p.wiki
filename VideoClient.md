Welcome to the LiveVideo-transfer-p2p wiki!

# Índice
- [Introducción](#introducci-n)
- [Desarrollo técnico](#desarrollo-t-cnico)
  * [Estructura](#estructura)
  * [Uso del programa](#uso-del-programa)
  * [Implementación y funcionalidad](#implementaci-n-y-funcionalidad)
    + [Subapartados como archv config, modulos, gestion de errores, etc](#subapartados-como-archv-config--modulos--gestion-de-errores--etc)
    + [Archivo de configuración](#archivo-de-configuraci-n)
    + [GUI](#gui)
    + [Interacción con el servidor de descubrimiento](#interacci-n-con-el-servidor-de-descubrimiento)
    + [Hilos](#hilos)
    + [Captura de video](#captura-de-video)
    + [LLamada](#llamada)
    + [Envío de video](#env-o-de-video)
    + [Recepción y reproducción de video](#recepci-n-y-reproducci-n-de-video)
    + [Control de flujo y congestión](#control-de-flujo-y-congesti-n)
    + [Control llamada](#control-llamada)

# Introducción
Esta wiki documenta la implementación de un cliente de de transmision de video entre peers, que ha sido desarrollado en este repositorio. En concreto, se exponen características importantes como la estructura, decisiones de diseño, descripción funcional o cuestiones técnicas de la implementación. Esta documentación sirve la función de manual para el desarrollador..

Entre otras, el cliente tiene las siguientes características:
- Transmisión de video unicast entre dos clientes que implementan la version 'V0' del programa.
- Soporte tanto para video Cam como para video externos (formato .avi).
- Soporte de operaciones básicas de flujo multimedia: PLAY, PAUSE y STOP.
- Control de flujo.
- Interacción con un servidor de descubrimiento que almacena información de usuarios de la aplicación,

# Desarrollo técnico
## Estructura
La implementación se ha organizado por módulos, siguiendo un modelo de orientación a objetos. En concreto hay 4 módulos, agrupados por funcionalidad:
- **practica3_client.py**: Fichero principal, contiene las clases de Acceso y VideoClient.
- **call[]().py**: Contiene la clase Call asociada a una llamada.
- **ds_request.py**: Módulo con funciones para hacer peticiones al Discover Server.
- **call_request.py**: Módulo con funciones para hacer peticiones de control de llamada.

Además de ello se tiene:
- **config[]().py**: Archivo de configuración donde se guardan diversos parámetros importantes para la ejecución del cliente.
- **Directorio de video**: Directorio donde se situará un video externo que se quiera enviar. El nombre del directorio y video se especifican en el archivo de configuración, que por defecto son "video" y "vtest.avi" respectivamente.
- **Directorio "imgs"**: Debe contener un fichero "webcam.gif".

Todos los elementos nombrados se sitúan en la raíz del directorio. Para esta estructura se han seguido principios de modularidad y reducir al mínimo posible el hardcodeo.
## Uso del programa
**Configuración previa**: 
- En el archivo de configuración indicar IP, puerto UDP para recibir video, modo de video, y en caso de que se envie un video externo indicar su nombre.
- Situar una imagen "webcam.gif" de pequeño tamaño en directorio "imgs", por ejemplo, [Ejemplo imagen](https://i.imgur.com/6yWde5x.gif).

Primeramente, en una terminal de linux (o equivalente con python 3 instalado) se ejecuta:

> $ python3 practica3_client.py

A continuación se nos abrirá la interfaz de acceso donde podemos registrarnos o iniciar sesión. Después de este paso se nos abre la interfaz del cliente, que muestra la salida del video, y una serie de botones:
- **Conectar**: Para realizar una llamada directamente con el usuario especificado.
- **Usuarios**: Muestra una lista de usuarios registrados en el servidor de descubrimiento, para hacerles una llamada.
- **Buscar**: Mostrar la información de un usuario especificado.
- **Cambiar Nick**: Registra un nuevo nick especificado en el servidor de descubrimiento con nuestros datos.
- **Salir**: Sale de la aplicación.

Cuando realizamos una llamada, se nos abrirá una ventana aparte que muestra el video recibido del otro peer, y también se muestran los siguientes botones además del de salida:
- **Colgar**: Termina una llamada en curso.
- **Pausar**: Pausa la llamada dejando de enviar video nuevo y no reproduciendo video recibido nuevo.
- **Reanudar**: Acción inversa de pausar.

También dispondremos de información en una barra de estado en la parte baja de la interfaz, que muestra los FPS del video de salida usado, y durante una llamada, los FPS del video recibido y los frames en el buffer.

## Implementación y funcionalidad

### Subapartados como archv config, modulos, gestion de errores, etc
### Archivo de configuración
El archivo de configuración _config.py_ almacena valores necesarios para la ejecución:
- **VERSION**: Version del cliente. Esta versión solo soporta 'V0'.
- **DS_ADRESS**: Dirección del servidor de descubrimiento.
- **DS_PORT**: Puerto del servidor de descubrimiento.
- **IP**: IP asociada al cliente.
- **UDP_port**: Puerto UDP asociado al cliente para recibir video
- **VIDEO_MODE**: Modo del video. False si se quiere usar la cam. True si se quiere usar un video externo.
- **VIDEO_DIR**: Directorio donde se almacena video externo que se quiere reproducir. Por defecto será "video".
- **VIDEO_FILE**: Nombre del fichero del video que se quiere reproducir. Solo se admite formato .avi
### GUI
Para implementar la interfaz de usario, se usa el módulo de python [appJar](http://appjar.info/) que es básicamente un envoltorio de Tkinter simplificado. 
Esta implementación de la interfaz se lleva a cabo enteramente en el fichero **practica3_client.py** que contiene dos clases, las cuales ambas instancian una interfaz de usuario de appJar. Una es la clase Access que simplemente controla el acceso mediante una consulta al DS a la otra instancia, que es de la clase VideoCliente, la principal.
Las interfaces son inicializadas al ser creadas, con elementos propios del módulo como *Label*, *Button*, *Image*, o *Widget* entre otros. Además estos elementos tienen sus propios métodos asociados que usaremos para mostrarlos, esconderlos o modificarlos.
Los botones definidos nos permiten interaccionar con la GUI, y sus comportamientos están definidos en el método de callback definido *buttonsCallback* (en ambas instancias).
Por último, la GUI también mostrará cambios frente a estímulos externos, por ejemplo, si recibimos una llamada y esta es aceptada, se abrirá una nueva ventana para mostrar el video recibido.
### Interacción con el servidor de descubrimiento
El servidor de descubrimiento guarda los usuarios registrados, actuando a modo de tablón de anuncios, en el que podemos registrarnos y consultar usuarios.

En la clase Access se controla el registro o sesión de un usuario. Si no estamos registrados, la aplicación recoge nuestros datos y hace una petición REGISTER. En caso de que dispongamos de un usuario (y no haya caducado pasadas 24h), y queremos iniciar sesión, la app hace una petición QUERY rescatando información del usuario y enviándola automáticamente con petición REGISTER justo al nick y password proporcionados. Esto se encuentra implementado en callBack de los botones correspondiente, llamando a una función del módulo ds_request.py.

En la clase principal, tenemos la opción de mostrar la info de un usuario (petición QUERY), mostrar todos los usuarios (petición LIST_USERS), cambiar de NICK (petición nueva de REGISTER) y conectar (peticion QUERY para llamar).  Esto se encuentra implementado en callBack de los botones correspondiente, llamando a una función del módulo ds_request.py.

Las funciones del módulo **ds_request.py** se encargan de construir los mensajes para el servidor, enviarlos por TCP al DS y obtener su respuesta.

### Hilos
Para que la aplicación pueda recibir paquetes, reproducir paquetes, capturar paquetes y atender comandos de llamada simultáneamente se utilizan hilos, que son los siguientes:
- **capturaVideo**: Hilo daemon, para capturar frames del video del cliente.
- **call_control**: Hilo daemon, que atiende comandos de control de llamada.
- **reproducirVideo**: Hilo para extraer frames del video recibido del buffer y reproducirlos. Se crea y termina con cada llamada.
- **recibir_frames**: Hilo para recibir paquetes UDP de video del peer de la llamada. Se crea y termina con cada llamada.

### Captura de video
En el método capturaVideo de la clase VideoClient se implementa la captura de frames del video, ya se sea de la cámara o de un video externo (loop infinito). Para ello se usará la librería de python [OpenCV](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_gui/py_video_display/py_video_display.html). **Este cliente solo admite videos en relación de aspecto 4:3, por lo que si se reproduce un video que no sea en 4:3, se ajustará a esta relación.**

El método se compone de un bucle infinito, que cada [(1/fps video) - tiempo de ejecucion] esperado en un time.sleep(), captura un frame y lo muestra en el GUI con *setImageData*. El tiempo de ejecución es un pequeño tiempo para compensar la ejecución que apróx. que podría ser 0.005s. 
### LLamada
Cuando se inicia una llamada, el método iniciar_llamada de la clase VideoCliente es invocado, el cual ajusta la GUI, abre la ventana de recepción de video, crea una nueva instancia de la clase Call, e inicia hilos de reproducción de buffer y recepción de video.

Cuando se finaliza una llamada se hace el proceso inverso, activando la condición de parada de ambos hilos, cerrando sockets y asignado la llamada a *None*.

La clase Call está implementada en call.py guarda parámetros asociados a una llamada como IPs o puertos entre otros, además de métodos como el de envio de video *enviar_frame* o recepción de video *recibir_frames*.

### Envío de video
Cuando existe una instancia de una llamada, el hilo de capturar frames en su bucle infinito, se encargará de construir paquetes con un frame y su cabecera en forma de bytes, e invocar al método *enviar_frame*, siempre que no haya una pausa activa.

### Recepción y reproducción de video
El método *recibir_frames*, de la clase Call, se encargará en un hilo de recibir los paquetes de los frames en el socket UDP correspondiente, extrayendo la información de su cabecera, y metiéndola junto al frame en un buffer (en forma de tupla: (id_frame, diccionario [info cabecera + frame])), para que se pueda reproducir.

Este buffer está implementado con una lista de python corriente, pero ordenada. Para conseguir esto, se ha utilizado la librería [bisect](https://docs.python.org/3/library/bisect.html), mediante la cual podemos insertar un elemento en una lista ordenada con bisect.insort(buffer, elem), este nuestro caso, estara ordenado por el frame id extraído de la cabecera.

Por su parte, el método *reproducirVideo* de la clase VideoClient, también en un hilo, se encarga de ir extrayendo del buffer ordenado los frames por el principio e ir reproduciéndolos (de manera parecida a *capturaVideo*) en la ventana abierta para ello. Para mantener los FPS acorde, esto se hara cada (1 / (fps + tiempo de ajuste)) - tiempo ejecucion). El tiempo de ajuste sirve para mantener la tasa FPS, y se explica en su subapartado dedicado.

### Control de flujo y congestión
El diseño recurrente en este tipo de transmisión multimedia es establecer un buffer mínimo antes de empezar a reproducir el video, y así se ha implementado en este cliente, con un tamaño fijo de 10 slots para almacenar apróx. 400 ms de video, teniendo en cuenta que la mayor parte de los videos estarán entre 20 y 30 fps.

El objetivo de este buffer es tener un margen en caso de que ocurran problemas de congestión, a la vez que intentar mantener un drenaje constante de este, que no es tarea trivial.

Teniendo en cuenta que la espera de reproducción entre frames es una aproximación y se puede producir ralentización en los fps, se ha añadido un factor de ajuste para intentar mantener el buffer constante.  Cuando el buffer esta por debajo de tamaño 5, se reproduce el video recibido a (FPS originales - 5), cuando el buffer tiene más de 20 frames se reproduce el video recibido a (FPS originales + 5) y cuando tien más de 35 frames se reproduce a (FPS originales + 10). En otro caso se mantienen los FPS originales. Con esto se consigue paliar la no exactitud del tiempo entre reproducción de Frames. Este valor se controla desde *recibir_frames* y es accedido por *reproducirVideo*.

Por lo que respecta al control de congestión se ha seguido el siguiente criterio: 
Si el retraso respecto con el timestamp del paquete recibido es mayor a 400ms, se enviarán los paquetes nuevos del video del cliente con calidad baja. Si este es menos de 200 ms, se enviarán con calidad alta. En otro caso se enviarán con calidad media. Esto será también controlado por el hilo de *recibir_frames*, que indicará al hilo de *capturaVideo* de que debe cambiar la resolución de los nuevos paquetes enviados, invocando al método *setImageResolution*.

### Control llamada
Método de la clase principal VideoClient, invocado en un hilo daemon, que se encarga de escuchar por el puerto TCP registrado comandos de control de llamada especificados como puede ser CALLING o CALL_HOLD entre otros. Cuando recibe un comando, tiene la tarea sencilla de parsearlo, y procesar la petición solicitada.