<h1>Práctica 3: Chat con Websockets</h1>
<p><img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/portada.png" alt="portada"></p>
<h1>Índice</h1>
<ul>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#introducci%C3%B3n">Introducción </a></li>
<li>
<a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#documentaci%C3%B3n-t%C3%A9cnica">Documentación técnica</a>
<ul>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#front-end">Front-end</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#back-end">Back-end</a></li>
</ul>
</li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#manual-de-usuario">Manual de usuario</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#mejoras">Mejoras</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#autores">Autores</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-3:-Websockets#licencia">Licencia</a></li>
</ul>

<h2>Introducción</h2>
<p>En esta práctica habrá que hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo.

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node.
</p>

<h2>Documentación técnica:</h2>
<p>Mi código de esta práctica se encuentra en mi <a href="https://github.com/Sianats/LTAW-Practicas/tree/main/P3">repositorio 3</a>. Una vez en este, seleccionaremos el contenido de la carpeta <strong>public</strong> y el archivo <strong>server.js</strong>.</p>

<h3>Front-end</h3>
<p>Tanto en los css como en el html, hay especificaciones de qué hace cada cosa. Por lo que solo me queda enseñar el resultado estético.</p>
<p>Una vez en el servidor, mi chat tiene esta apariencia (inspirada en la red social WhatsApp):<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/1.png" alt=""; width="600px"></p>
<p>Puedes personalizarlo un poco más, introduciendo un usuario (si no lo especificas, tu user se llamará Anónimo por defecto):<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/2.png" alt=""; width="600px"></p>
<p>Y cuando se vaya alguien del chat, también te saltará un aviso. Quedaría con la siguiente forma:
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/3.png" alt=""; width="600px"></p>

<h3>Back-end</h3>
<p>Adjunto mi código, con sus funciones explicadas una a una en los comentarios del propio:
<ol>
<ul>
<li>Código del archivo Client.js:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/client1.png" alt=""; width="600px"><br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/client2.png" alt=""; width="600px"><br></li>
<li>Código del archivo server.js: <br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/servidor1.png" alt=""; width="600px"> <br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P3/servidor2.png" alt=""; width="600px"></li>
</ul>
</ol>
</p>
<h2>Manual de usuario</h2>
Una vez descargado el repositorio y abierto en nuestro editor de código, hay que instalar los siguientes paquetes, introduciendo los siguientes comandos en el terminal integrado de la carpeta:
<ol>
<ul>
<li>npm i websocket</li>
<li>npm i socket.io</li>
<li>npm i express</li>
<li>npm i colors</li>
</ul>
</ol>
<p>Asegurate de tener primero instalado Node.js en tu ordenador, sino no funcionará. Una vez todo instalado, escribe en el terminal el comando:<br>
<strong>node server.js</strong>
</p>
![Captura de pantalla (391)](https://user-images.githubusercontent.com/79252137/169617176-26bf46af-f758-4af3-aa4e-2eac9c3aa2fb.png)

<p>Después, ves a tu navegador e introduce la URL: localhost:9090. ¡Ahora ya estás dentro de mi chat! usa el comando /help para ver los comandos disponibles y su uso, habla con más gente conectada al servidor, establece un nombre de usuario...</p>

<h2>Mejoras</h2>
<p>A demás de cumplir todas las especificaciones he incluido las siguientes mejoras.</p>
<ul>
<li>Incorporación de mensaje de notificación</li>
<li>Personalización de nombre de usuario</li>
<li>Notificación cuando alguien está escribiendo</li>
</ul>

<h2>Autores</h2>
<ul>
<li><a href="https://github.com/Sianats">Anaïs Torres Martínez</a></li>
</ul>

<h2>Licencia</h2>
<p><img src="https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png" alt="Imagen"></p>