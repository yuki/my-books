
# Instalar Bootstrap {#instalar-bootstrap}

Bootstrap es un framework CSS que proporciona estilos y componentes ya preparados para construir interfaces web de forma rápida. Podemos utilizarlo en un proyecto Vue 3 para disponer de botones, formularios, tarjetas, menús de navegación, modales y un sistema de rejilla (*grid*) adaptable a diferentes tamaños de pantalla.

Existen varias formas de incorporar Bootstrap a Vue. En este anexo utilizaremos [npm]{.commandbox}, ya que es la opción más adecuada cuando trabajamos con proyectos creados mediante Vite. Desde la terminal, situándonos en la carpeta raíz del proyecto Vue, ejecutamos:

::: mycode
[Instalar dependencia]{.title}

``` console
ruben@archy:~/proyecto $ npm install bootstrap
```
:::

Este comando **descarga Bootstrap y lo añade como dependencia del proyecto**. Bootstrap incluye los estilos CSS y también una parte de JavaScript que permite utilizar componentes interactivos, como los menús desplegables, los modales o los acordeones.

::: warnbox
Si no importamos la parte JavaScript, algunos componentes no funcionarán.
:::

# Importar Bootstrap en Vue {#importar-bootstrap-vue}

Para que Bootstrap esté disponible en toda la aplicación, debemos importar su hoja de estilos en el punto de entrada del proyecto, normalmente el archivo [src/main.js]{.configfile}.

::: mycode
[Usar estilo en Vue]{.title}

``` javascript
import { createApp } from 'vue'
import App from './App.vue'

import 'bootstrap/dist/css/bootstrap.min.css'

createApp(App).mount('#app')
```
:::

A partir de este momento podemos utilizar las clases CSS de Bootstrap en cualquier componente Vue. Por ejemplo, podemos crear un componente con distintos elementos:

::: mycode
[Usar estilo en Vue]{.title}

``` vue
<template>
  <div class="container mt-4">
    <h1 class="text-primary">Mi aplicación Vue</h1>

    <div class="alert alert-success">
      Bootstrap está funcionando correctamente.
    </div>

    <button class="btn btn-primary">
      Aceptar
    </button>
  </div>
</template>
```
:::

::: infobox
No necesitamos importar Bootstrap en cada componente, ya que la hoja de estilos se ha incorporado globalmente.
:::

# Utilizar los componentes JavaScript de Bootstrap {#importar-javascript-bootstrap-vue}

Algunos componentes de Bootstrap necesitan JavaScript para funcionar. Por ejemplo, los modales, los desplegables o los elementos colapsables. Podemos instalar también el código JavaScript de Bootstrap mediante una importación en [src/main.js]{.configfile}:


::: mycode
[Usar estilo en Vue]{.title}

``` javascript
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
```
:::


El archivo [bootstrap.bundle.min.js]{.configfile} incluye Bootstrap y Popper, una biblioteca utilizada por determinados componentes para gestionar elementos como los desplegables y los tooltips.

Sin embargo, debemos tener cuidado al combinar el JavaScript de Bootstrap con Vue. Ambos sistemas pueden intentar controlar los mismos elementos del DOM, lo que puede provocar comportamientos inesperados.

Para proyectos Vue, cuando un componente interactivo necesita integrarse estrechamente con la reactividad de Vue, puede resultar más conveniente utilizar una biblioteca de componentes diseñada específicamente para Vue.

# Bootstrap y Vue: buenas prácticas {#bootstrap-vue-buenas-practicas}

Aunque Bootstrap puede utilizarse perfectamente en Vue, debemos tener en cuenta algunas consideraciones:

- **Utilizar las clases CSS:** podemos aprovechar el sistema de rejilla, los colores, los márgenes, los botones y los formularios directamente desde las plantillas Vue.
- **Evitar manipular el DOM directamente:** Vue debe ser el encargado de controlar la estructura y el estado de los componentes.
- **No mezclar responsabilidades:** Bootstrap proporciona estilos, mientras que Vue gestiona la lógica, los datos y la reactividad de la aplicación.
- **Evitar conflictos de estilos:** si definimos CSS propio, debemos comprobar que no sobrescribe accidentalmente los estilos de Bootstrap.

En definitiva, Bootstrap puede utilizarse como complemento de Vue para agilizar el diseño de interfaces. No sustituye a Vue ni a sus componentes, sino que proporciona una colección de estilos y herramientas visuales que podemos aprovechar dentro de nuestras plantillas.


