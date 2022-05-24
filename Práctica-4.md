# Portada

![portada](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P4/wiki/p4.png)

# Índice de contenidos
* [Documentación técnica](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-4#documentación-técnica)
* [Manual de usuario](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-4#manual-de-usuario)
* [Mejoras](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-4#mejoras)

# Documentación técnica
Se crea un Server Chat.

Se usan los siguientes archivos:
* dist: Donde se encuentra el empaquetado de la aplicación.
* index.html: Archivo html del proceso de renderizado, la interfaz gráfica.
* index.js: Archivo js del proceso de renderizado, la interfaz gráfica.
* style.css: Archivo css del proceso de renderizado, la interfaz gráfica.
* main.js: Programa principal del procesado principal de la web (servidor).
* package-lock y package: Donde se encuentran las dependencias del programa.
* node_modules: Se encuentran los módulos instalados en node.
* public: Es igual que en la [Práctica 3](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-3#documentación-técnica)

## Proceso Principal
* main.js, sirve para arrancar la aplicación, abrir los navegadores y gestionar los procesos. Está basado en la P3, (es un servidor al que le llegan mensajes, pero añadiéndole módulos como ip, process, electron...) y el server.js se le añade código sin afectar a lo demás.
1. Se crea la app de electron con el método electron.app.on() y se le añade el evento ready para cuando haya cargado.
2. Se carga el fichero de la interfaz gráfica con el método win.loadFile(fichero).
3. Se envia  al proceso de renderizado, la información obtenida del sistema con el evento **ready-to-show** y el método **win.on()**. También se envían los datos, mensajes y número de usuarios conectados con win.webContents.send(nombre del evento, msg). Además, se reciben mensajes del renderizador.

## Proceso de Renderizado
Renderiza la información de cada ventana.

Está formada por:
* La página principal, index.html y tiene su propia hoja de estilo llamada style.css.
* Para renderizar la información de cada ventana se usa index.js.

# Manual de usuario
Para visitar el chat, hay que seguir los siguientes pasos:
1. Desde **Visual Studio Code** se accede al botón *Source Control* de la barra lateral izquierda y de ahí se selecciona el botón azul que aparece llamado *Clone Repository*. Se añade este [url](https://github.com/raquelgalan/LTAW-Practicas.git ).
Se elige dónde guardar los archivos.

2. Instalar los paquetes de node, que son fundamentales para el uso del Chat Server. Dentro de la carpeta P4 de los archivos que se han descargado, ejecuta los comandos: 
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
```javascript
$ npm install ip
``` 
```javascript
$ npm install process
``` 
4. En la carpeta *P4* y con el botón derecho se selecciona *Open in Integrated Terminal*. También se puede abrir un terminal externo al VSC.  
Se introduce el comando:  
```javascript
npm start
```  
5. Se abre una o varias páginas de navegador web, se recomienda [Firefox](https://www.mozilla.org/es-ES/firefox/new/), y se introduce la URL de la dirección IP local **127.0.0.1** y el puerto **9090**  
```javascript
127.0.0.1:9090
```
 o 
```javascript
localhost:9090
```  
4. ¡¡Ya se puede chatear!! Solo hay que escribir el nickname si se quiere y escribir texto para enviárselo a todos los demás usuarios conectados, cada vez que lo hagas o que desde otra página te escriban va a sonar un aviso de ello. ¡A disfrutar!

# Mejoras
Se han realizado las siguientes mejoras en el chat:
* Empaquetado de la app, para el sistema operativo Windows mediante el comando npm run dist.
* Mostrar más información del sistema: Arquitectura, plataforma y directorio.

# Autora

[Raquel Galán Montes](https://github.com/raquelgalan)

![Autora](https://github.com/raquelgalan/LTAW-Practicas/blob/main/P0/wiki/yo.png)

# Enlaces importantes para la realización de las prácticas
1. [_Wiki de LTAW de Obijuan_](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
2. [_Visual Studio Code_](https://code.visualstudio.com)
3. [_Markdown_](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki/S1:-Lenguajes-de-marcado.-Markdown)

# Licencia

![Licencia](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P4/wiki/attribution-share-alike-creative-commons-license.png)
