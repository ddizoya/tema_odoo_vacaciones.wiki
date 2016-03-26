###[Tema Odoo 9](https://www.odoo.com/documentation/9.0/howtos/themes.html).
    Paros realizados por mí, siguiendo el tutorial. 
* Creación de la estructura básica:
 * __ openerp __.py
 * __ init __.py
 * views _(carpeta)_
 * static _(carpeta)_

* Creamos layout.xml y lo declaramos en __ opernerp __.py. Dentro tendremos la distribución de los elementos de nuestro tema.
* Creamos pages.xml y lo declaramos también en __ openerp __.py:
 * Dentro de template declaramos el contenido que va a tener según html.
 * Dentro de record, lo alojamos en el modelo menú de la web.

* Creamos vacaciones.xml básicamente siguiendo el mismo esquema que con pages.xml.
 * Añadimos una foto en static/src/img.
 * Añadimos a mayores el enlace de dónde se encuentra nuestra foto alojada. 

* Creamos assets.xml para cargar la hoja de estilo que aplicaremos a vacaciones. 
 * Creamos la hoja de estilo dentro de static/src/style. _El estilo empleado es .css y no .less como el del tutorial._
 * Cargamos desde assets.xml la hoja de estilo.
