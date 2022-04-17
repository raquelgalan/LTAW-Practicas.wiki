# Portada

![portada](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P1/wiki/p1.png)

# Índice de contenidos
* [Documentación técnica](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#documentación-técnica)
  * [Front-end](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#front-end)
  * [Back-end](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#back-end)
* [Manual de usuario](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#manual-de-usuario)
* [Mejoras](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#mejoras)
  * [Front-end](https://github.com/raquelgalan/LTAW-Practicas/wiki/Práctica-1#front-end)

# Documentación técnica
Nuestro proyecto consiste en crear una aplicación web que sea una tienda on-line.
Dentro de la carpeta "P1" del repositorio, nos vamos a encontrar con:
* Archivos **HTML**
* Archivos **CSS**
* Un archivo **JS**
* Un archivo favicon.ico como mejora
* Carpeta **wiki**, donde se encuentran las imágenes y un archivo **JS** como mejora

La tienda es de ARTE, la cual está dividida en:
* el **Front-end**, que es lo que **ve el usuario**
* el **Back-end**, que es el **servidor web**

## Front-end
La parte de la tienda que **ve el usuario** la constituye el diseño y los gráficos. Está formada por una página principal (tienda.js) y 4 páginas estáticas, en HTML y CSS de cada uno de los 3 artículos de la web de ARTE, además de la página de error. Desde la página de cada artículo y desde la página de error se puede volver a la principal principal. Se ha añadido como mejora una página JavaScript.

## Back-end
El **servidor web** se ha implementado utilizando el entorno **[nodejs](https://nodejs.org/es/)**.  
La página principal (tienda.js) se aloja en el servidor web, e interactúa con el Front-end. El código de la página principal contiene:

1. Los módulos a importar:
* **http**
* **fs**
* **url** (Se añade el recurso url)  

2. La constante del **puerto 9090** que es en el que escucha el servidor. 
3. Se crea el servidor con el módulo **http**, al que se le llama **server**:  

```javascript
const server = http.createServer(req, res);
```
4. Se activa el servidor para escuchar las peticiones.
El servidor sirve correctamente archivos html, css, javascript imágenes y gifs.

Si se solicita algún **recurso no disponible, se genera una página html de error.**

# Manual de usuario
Para visitar la tienda de ARTE, hay que seguir los siguientes pasos:
1. Desde **Visual Studio Code** se accede al botón *Source Control* de la barra lateral izquierda y de ahí se selecciona el botón azul que aparece llamado *Clone Repository*. Se añade este [url](https://github.com/raquelgalan/LTAW-Practicas.git ).
Se elige dónde guardar los archivos.
2. Se abre la carpeta *P1* y con el botón derecho se selecciona *Open in Integrated Terminal*. También se puede abrir un terminal externo al VSC.  
Se introduce el comando  
```javascript
node tienda.js
```  
3. Se abre un navegador web, se recomienda [Firefox](https://www.mozilla.org/es-ES/firefox/new/), y se introduce la URL de la dirección IP local **127.0.0.1** y el puerto **9090**  
```javascript
127.0.0.1:9090
```
 o 
```javascript
localhost:9090
```  
4. ¡¡Ya se puede navegar por la tienda de ARTE!!

# Mejoras

## Front-end  
Se han incluido mejoras a nivel de front-end, que corresponden a burbujas en movimiento subiendo por el logo de las diferentes páginas y a personalizar el favicon.

# Autora

[Raquel Galán Montes](https://github.com/raquelgalan)

![Autora](https://github.com/raquelgalan/LTAW-Practicas/blob/main/P0/wiki/yo.png)

# Enlaces importantes para la realización de las prácticas
1. [_Wiki de LTAW de Obijuan_](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
2. [_Visual Studio Code_](https://code.visualstudio.com)
3. [_Nodejs_](https://nodejs.org/es/)
4. [_JavaScript_](https://developer.mozilla.org/es/docs/Web/JavaScript)
5. [_HTTP_](https://developer.mozilla.org/es/docs/Web/HTTP)


# Licencia

![Licencia](https://github.com/raquelgalan/LTAW-Practicas/raw/main/P1/wiki/attribution-share-alike-creative-commons-license.png)
