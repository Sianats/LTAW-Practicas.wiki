<h1>Práctica 1: Node.js: Tienda básica</h1>
<p><img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/portada.jpg" alt="portada"></p>
<h1>Índice</h1>
<ul>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#introducci%C3%B3n">Introducción </a></li>
<li>
<a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#documentaci%C3%B3n-t%C3%A9cnica">Documentación técnica</a>
<ul>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#front-end">Front-end</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#back-end">Back-end</a></li>
</ul>
</li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#manual-de-usuario">Manual de usuario</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#mejoras">Mejoras</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#autores">Autores</a></li>
<li><a href="https://github.com/Sianats/LTAW-Practicas/wiki/Pr%C3%A1ctica-1:-Tienda-b%C3%A1sica#licencia">Licencia</a></li>
</ul>

<h2>Introducción</h2>
<p>El objetivo de esta práctica es hacer la aplicación web de una tienda básica, que integre el servidor web (back-end) como la presentación al usuario (front-end) usando Node.js y aplicando los conocimientos obtenidos en CSAAI para desarrollar el front-end.
</p>

<h2>Documentación técnica:</h2>
<p>Mi código de esta práctica se encuentra en mi <a href="https://github.com/Sianats/LTAW-Practicas/tree/main/P1">repositorio 1</a>. Una vez en este, seleccionaremos el contenido de las carpetas <strong>js, fotos</strong> y los archivos fuera de carpeta específica (siempre dentro de la P1). El más importante y principal es el <strong>tienda.js</strong>.</p>

<h3>Front-end</h3>
Este es el código de mis html con comentarios sobre el uso de cada parte.
<ol>
<ul>
<li>Código del archivo tienda.html:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/tienda.html1.png" alt=""; width="800px"><br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/tienda.html2.png" alt=""; width="800px"></li>
<li>Código del archivo productos.html: <br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/productos.png" alt="";></li>
</ul>
</ol>
<p>En los css hay especificaciones de qué función tiene cada parte del código. Solo me queda enseñar el resultado estético.</p>
<p>Esta es mi página principal. Está inspirada en una tienda real en Ibiza.<br>
<p>Por las especificaciones, no será la principal puesto que tiene que enseñar los productos disponibles.<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/1.png" alt=""; width="800px"></p>
<p>La página principal que te enseñará al principio es la siguiente:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/2.png" alt=""; width="800px"></p>
<p>Esta es la página específica de cada producto, con más información sobre este:
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/3.png" alt=""; width="800px"></p>
<p>Esta es la página de error cuando intentas acceder a un recurso inválido:
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/4.png" alt=""; width="800px"></p>

<h3>Back-end</h3>
<p>Adjunto mi código, con sus funciones explicadas una a una en los comentarios del propio:
<ol>
<ul>
<li>Código del archivo Tienda.js:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/tienda.js.png" alt=""; width="600px"><br>
</ul>
</ol>
</p>
<h2>Manual de usuario</h2>
Una vez descargado el repositorio y abierto en nuestro editor de código, hay que asegurarse de tener instalado Node.js en nuestro navegador.
<p>Para acceder a la página, abre el terminal integrado de la carpeta donde se encuentra la tienda.js (en este caso la P1) y escribe el siguiente comando:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/5.png" alt=""; width="600px"> <br> Para cerrar el servidor solo hay que pulsar ctrl + C en el terminal.</p>
<p>Después, accede a tu navegador y escribe la URL: localhost:9090. Esta es mi página principal. Está inspirada en una tienda real en Ibiza.<br>
<p>Para ver esta página concreta, al pulsar el logo del 25 aniversario te llevará aquí:<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/1.png" alt=""; width="800px"></p>
<p>La página principal que te enseñará al principio es la siguiente. Te enseña los productos (en específico los de la categoría calor, pero puedes 
ver otros pulsando en productos->frío). También puedes ir a 'Acerca de' o 'Contacto' para ver más información de la tienda y de sus políticas.<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/2.png" alt=""; width="800px"></p>
<p>Al pulsar en la foto de un producto, nos aparece la página específica de este, con más información:
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/3.png" alt=""; width="800px"></p>
<p>Si pulsas o intentas acceder a algún recurso que no está disponible (como por ejemplo las opciones carrito, usuario o búsqueda) te llevará
a la página de error. En ella puedes volver a la página de los productos pulsando el enlace de debajo del gif.<br>
<img src="https://github.com/Sianats/LTAW-Practicas/blob/main/P0/wiki/P1/4.png" alt=""; width="800px"></p>

<h2>Mejoras</h2>
<p>A demás de cumplir todas las especificaciones, he incluido las siguientes mejoras:</p>
<ul>
<li>pop-up con aviso de política de cookies que puedes aceptar o ver más información al respecto</li>
<li>Sliders, barras desplegables...</li>
<li>Una página principal digna de página web real</li>
<li>Más apartados como 'contacto' o 'acerca de' donde hay más información</li>
</ul>

<h2>Autores</h2>
<ul>
<li><a href="https://github.com/Sianats">Anaïs Torres Martínez</a></li>
</ul>

<h2>Licencia</h2>
<p><img src="https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png" alt="Imagen"></p>