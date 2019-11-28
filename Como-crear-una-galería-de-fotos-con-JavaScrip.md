* Empezando por el elemento body, añadimos una función onload para que podamos realizar el trabajo con los siguientes elementos. 
* Hay dos funciones de onclick que tanto prev() y onclick utilizaremos para javaScript... por supuesto en disabled, porque el objetivo es que un botón esté desactivado cuando ya hemos visto todas las imágenes completas. 


`>  <body onload="onload()">`
`>      <h1 id="title">Galería de fotos</h1>``
`>      <div class="gallery">`
`>          <button id="prevBtn" onclick="prev()" disabled="disabled">Anterior</button>`
`>          <img width="300" id="img" src="(img0.jpg)" alt="imagen galería">`
`>          <button id="nextBtn" onclick="next()" disabled="disabled">Siguiente</button>`
`>      </div>`
`>  </body>`



