# Portada

![portada](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P3/wiki/p3.png)

# Índice de contenidos
* [Documentación técnica](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-3#documentación-técnica)
* [Manual de usuario](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-3#manual-de-usuario)
* [Mejoras](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-3#mejoras)

# Documentación técnica
Nuestro proyecto consiste en crear una ***Web de chat*** por medio del uso de websockets y el uso de la biblioteca Socket.io.

Los ficheros usados son:
* package-lock.json -> Con las dependencias del programa.
* package.json -> Con la información principal del programa.
* Chat_server.js -> Servidor web.
 > * Public -> Dentro de esta carpeta están las páginas estáticas.
 > > * Chat_client.js -> Programa del cliente-navegador.
 > > * chat.css -> Con la hoja de estilos.
> >  * chat.html -> Es la página del chat.

## Front end
Está formado por páginas estáticas las cuales están en la carpeta public.

**Chat_client.js**
Se utilizan los elementos de la interfaz y la pantalla de visualización. Se crea el websocket para conectar con el servidor. Se configuran diferentes parámetros como la disposición de botones de envío, colores, formas o fondos. Además de añadir el sonido.
Cuando se pulsa el botón de enviar se produce el envío del mensaje y se vuelve a la situación inicial.

**chat.css**
Es donde se crea la presentación del chat.

**chat.html**
La página se compone por texto y una pantalla de visualización en la que se introduce texto que envía el usuario.

## Back end
1. Se importan los módulos socket, http, express y colors.
2. Se determina el puerto en el que el servidor escucha mediante la creación de un servidor web, una aplicación web (usando express()), un servidor asociado a la aplicación anterior y el servidor de websockets (asociado al servidor web).
3. Se definen los puntos de entrada de la aplicación web (index.html)
4. Se gestionan los sockets.io mediante eventos de nueva conexión, desconexión y mensaje, donde se pueden dar dos tipos de mensaje: 
4.1. Comunes a todos los clientes (io.send(mensaje))
4.2. No comunes a todos los clientes, los comandos (socket.send(mensaje))
4.2.1 Los comandos utilizados son los siguientes:
> * /help
> * /list
> * /hello
> * /date
> * /otros <- Incorrecto


# Manual de usuario
Para visitar el chat, hay que seguir los siguientes pasos:
1. Instalar las dependencias: Ejecutar el comando: 
```javascript
$ npm install
``` 
```javascript
$ npm install websocket
``` 
```javascript
$ npm install socket.io
``` 
```javascript
$ npm install express
``` 
```javascript
$ npm install colors
``` 
3. Desde **Visual Studio Code** se accede al botón *Source Control* de la barra lateral izquierda y de ahí se selecciona el botón azul que aparece llamado *Clone Repository*. Se añade este [url](https://github.com/raquelgalan/LTAW-Practicas.git ).
Se elige dónde guardar los archivos.
4. Se abre la carpeta *P3* y con el botón derecho se selecciona *Open in Integrated Terminal*. También se puede abrir un terminal externo al VSC.  
Para lanzar el servidor se introduce el comando:  
```javascript
node server.js 
```  
5. Se abre un navegador web, se recomienda [Firefox](https://www.mozilla.org/es-ES/firefox/new/), y se introduce la URL de la dirección IP local **127.0.0.1** y el puerto **9090**  
```javascript
127.0.0.1:9090
```
 o 
```javascript
localhost:9090
```  
4. ¡¡Ya se puede chatear!! Solo hay que escribir el nickname si se quiere y escribir texto para enviárselo a todos los demás usuarios conectados.

# Mejoras
Se han realizado las siguientes mejoras en el chat:
* 	Cuando se reciben mensajes aparece un sonido.
* 	Los nicknames están permitidos en el chat.
* 	Se muestran los usuarios que están conectados.


# Autora

[Raquel Galán Montes](https://github.com/raquelgalan)

![Autora](https://github.com/raquelgalan/LTAW-Practicas/blob/main/P0/wiki/yo.png)

# Enlaces importantes para la realización de las prácticas
1. [_Wiki de LTAW de Obijuan_](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
2. [_Visual Studio Code_](https://code.visualstudio.com)
3. [_Markdown_](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki/S1:-Lenguajes-de-marcado.-Markdown)

# Licencia

![Licencia](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P3/wiki/attribution-share-alike-creative-commons-license.png)




