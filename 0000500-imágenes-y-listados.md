# Imágenes &lt; img &gt;
~~~
Nota: Los navegadores no siempre muestran la imagen a la que el elemento hace referencia. Es el caso de los navegadores no gráficos
(incluyendo aquellos usados por personas con problemas de visión), sí el usuario elige no mostrar la imagen, o sí el navegador es incapaz 
de mostrarla porque no es válida o soportada. En ese caso, el navegador la reemplazará con el texto definido en el atributo alt.
~~~

## Atributos
Este elemento incluye atributos globales.

* alt
Este atributo define el texto alternativo que describe la imagen, texto que los usuarios verán si la URL de la imagen es errónea o la imagen tiene un formato no soportado o si la imagen aún no se ha descargado.
~~~
Nota: Omitir este atributo indica que la imagen es una parte clave del contenido, y no tiene equivalencia textual. Establecer este atributo
 como cadena vacía indica que la imagen no es una parte clave del contenido; los navegadores no gráficos pueden omitirlo.
~~~

* height
La altura de la imagen en píxeles CSS en HTML5 o píxeles o como porcentaje en HTML4.

* src
La URL de la imagen. Este atributo es obligatorio para el elemento <img>. En navegadores que soportan srcset, src es tratado como imagen candidata con una densidad del píxel 1x sino una imagen estará definida en srcset o srcset contiene ancho.

* width
El ancho de la imagen en píxeles CSS en HTML5, o píxeles o porcentaje en HTML4.

## Formatos de imagen soportada
El estándar de HTML no ofrece una lista de formatos de imagen soportados, de modo que cada agente de usuario soporta diferentes conjuntos de formatos. Gecko soporta:

* JPEG
* GIF, including animated GIFs
* PNG
* APNG
* SVG
* BMP
* BMP ICO
* PNG ICO
`Nota: Soporte para formato XBM fue eliminado en Gecko 1.9.2.`

## Interacción con CSS
Respecto a CSS, una <img> es un elemento de reemplazo. No tiene base, asi que cuando las imágenes se usan en un contexto de formato en línea con vertical-align: baseline, el bajo de la imagen se posa sobre la base del contenedor.

Dependiendo de su tipo, una imagen puede tener ancho y alto intrínseco, pero no necesariamente. Por ejempo, las imagenes SVG no tienen dimensiones intrínsecas.

Ejemplo 1

`<img src="mdn-logo-sm.png" alt="MDN">`

Ejemplo 2: Enlace con imagen

`<a href="https://developer.mozilla.org/"><img src="mdn-logo-sm.png" alt="MDN"></a>`


<picture>, <object> and <embed> elements