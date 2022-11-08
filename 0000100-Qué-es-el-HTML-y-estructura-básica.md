# Qué es HTML
- Son las siglas de:
    - **H**yper**T**ext
    - **M**arkup
    - **L**anguage

- HTTP y URL
    - **H**yper**T**ext **T**ransfer **P**rotocol
    - **U**niform **R**esource **L**ocator## Sintaxis de HTML

# Estructura
La estructura HTML de una página web se compone de:

`las etiquetas <html>, que indica el comienzo de la página; `

`<head>, que contiene información más descriptiva sobre el sitio;`

`<body>, que conforma todos los elementos visibles de la página.`

<img width="1086" alt="image" src="https://user-images.githubusercontent.com/55489755/200542483-ade26650-6e47-4987-89e7-0d50b5f7514b.png">

## **Cabecera (HEAD) de un documento HTML**
La **HEAD** es la primera de las dos partes en que se estructura un documento HTML.
En la HEAD **reside información acerca del documento**, y generalmente no se ve cuando se navega por él. 
### Elementos del HEAD:
* `<TITLE>` que es título de la página. Es lo que el navegador se guarda en el "Bookmarks"
* `<META NAME="keywords" CONTENT="HTML, internet  ">` Permite definir las palabras clave del documento. Las keywords son aquellos criterios a los que responde un buscador para ofrecerle al usuario páginas HTML como respuesta. Antes se usaba mucho pero hoy google no las tiene en cuenta por un mal uso en el pasado. Las palabras clave que contiene la página van separadas por comas. 
* `<META NAME="description" CONTENT="Manual para escribir HTML.">` Este otro sirve para que los buscadores puedan ofrecer un breve resumen de los contenidos de tu página.
* `<meta charset="UTF-8">` ó `<meta http-equiv="Content-Type" content="text/html; charset=utf-8">` Indica la tabla de caracteres que se ha empleado al escribir la página. De no usarlo, puede ocurrir que el navegador no muestre correctamente los caracteres especiales no ascii, tales como acentos, letras de alfabetos no occidentales, etc., que se hayan quedado sin [codificar](https://www.uv.es/jac/guia/coditext.htm) de la forma típica en html.
* `<meta name="viewport" content="width=device-width, initial-scale=1.0">` Controla como se visualiza la página.

## **Cuerpo (BODY) de un documento HTML**
Contiene todos los elementos que se ven en una página web.