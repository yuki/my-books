
# Proceso de "compilación" {#proceso-compilación}

Durante el desarrollo de una aplicación Vue 3, utilizamos un **servidor de desarrollo** ([Vite](https://vite.dev/)) que permite visualizar los cambios prácticamente al instante. Sin embargo, este entorno está diseñado para facilitar la programación y la depuración, no para publicar la aplicación en Internet.

Antes de desplegar una aplicación, debemos preparar una versión optimizada para producción. Este proceso incluye la "compilación" de los archivos, la transformación del código, la optimización de los recursos y la generación de los archivos que finalmente se servirán al navegador.

En un proyecto Vue 3 creado con Vite, el proceso de "compilación" genera normalmente una carpeta llamada [dist/]{.configdir}, que contiene los archivos necesarios para ejecutar la aplicación en un **servidor web estático**.

## Desarrollo frente a producción {#desarrollo-frente-producción}

Para diferenciar entre desarrollo y producción sirva la siguiente tabla diferenciando distintas características

| Característica | Desarrollo | Producción |
|---|---|---|
| Objetivo | Facilitar la programación | Publicar la aplicación |
| Servidor | Servidor de desarrollo de Vite | Servidor web o alojamiento estático |
| Código | Preparado para desarrollar y depurar | Compilado y optimizado |
| Errores | Información detallada para depuración | Menos información de depuración |
| Recursos | Pueden servirse por separado durante el desarrollo | Se optimizan y empaquetan cuando corresponde |
| Rendimiento | Prioriza la rapidez durante el desarrollo | Prioriza la carga y ejecución eficientes |

Table: Comparativa entre desarrollo y producción {tablename=yukitblrcol colspec=X[1,l]X[2,l]X[2,l]}


La compilación no convierte Vue en una aplicación de servidor. En una aplicación Vue tradicional, el código se ejecuta principalmente en el navegador del usuario. El servidor web entrega los archivos HTML, CSS y JavaScript, y el navegador ejecuta la aplicación.

Por tanto, debemos distinguir entre **compilar una aplicación** y **desplegarla**:

- **Compilar:** generar los archivos preparados para producción.
- **Desplegar:** publicar esos archivos en un servidor o plataforma de alojamiento para que los usuarios puedan acceder a ellos.

Por ejemplo, podemos compilar una aplicación en nuestro ordenador y después subir el contenido de [dist/]{.configdir} a un servicio de alojamiento estático.

::: infobox
Normalmente se denomina **compilar** al proceso de traducir un código escrito en un lenguaje de programación a código máquina.
:::


# El comando [npm run build]{.verbatim} {#comando-npm-run-build}

En un proyecto Vue 3 creado con Vite, el archivo [package.json]{.configfile} suele incluir varios scripts para realizar las tareas habituales del proyecto.

Un ejemplo simplificado sería el siguiente:

::: mycode
[Scripts en package.json]{.title}

``` json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```
:::

Cada comando tiene una finalidad diferente:

- [npm run dev]{.commandbox}: inicia el servidor de desarrollo.
- [npm run build]{.commandbox}: compila la aplicación para producción.
- [npm run preview]{.commandbox}: permite comprobar localmente la versión compilada.

## Compilar la aplicación {#compilar-aplicación}

Para generar la versión de producción, ejecutamos desde la terminal, en la carpeta raíz del proyecto:

::: mycode
["Compilar" proyecto]{.title}

``` bash
npm run build
```
:::

Vite analiza los archivos de la aplicación, procesa las dependencias y genera los recursos necesarios para su publicación.

Si la compilación finaliza correctamente, se crea la carpeta [dist/]{.configdir}, con una estructura similar a esta:

::: mycode
[Estructura de ficheros]{.title}

``` text
mi-aplicacion/
├── ...
└── dist/
    ├── index.html
    └── assets/
        ├── index-a1b2c3.js
        └── index-d4e5f6.css
```
:::

Los nombres de los archivos generados pueden variar. Es habitual que Vite incluya identificadores en los nombres de los recursos para facilitar su almacenamiento en caché y evitar problemas cuando se publica una versión nueva.

La carpeta [dist/]{.configdir} es el resultado que debemos publicar. **No es necesario subir [node_modules/]{.configdir} al alojamiento estático**, ya que las dependencias se incorporan al proceso de compilación según corresponda.


## Comprobar la versión compilada {#comprobar-versión-compilada}

Antes de desplegar la aplicación, podemos probar el resultado mediante:

::: mycode
[Comprobar versión compilada]{.title}

``` bash
npm run preview
```
:::

Vite inicia un servidor local que permite visualizar la versión generada en [dist/]{.configdir}. Este paso resulta útil para detectar errores que podrían no haberse apreciado durante el desarrollo. No obstante, [vite preview]{.commandbox} está pensado para comprobar la compilación localmente; **no sustituye a un servidor de producción**.

::: errorbox
[vite preview]{.commandbox} está pensado para comprobar la compilación localmente; **no sustituye a un servidor de producción**.
:::

Es importante recordar que modificar un archivo de [src/]{.configdir} después de compilar no actualiza automáticamente el contenido de [dist/]{.configdir}. Debemos ejecutar de nuevo [npm run build]{.commandbox} para generar una versión actualizada.


# Variables de entorno {#variables-entorno}

Las aplicaciones suelen necesitar valores de configuración que pueden variar según el entorno en el que se ejecutan. Por ejemplo:

- La dirección de una API REST.
- La URL de un servicio externo.
- Un indicador para activar o desactivar una funcionalidad.
- El modo de funcionamiento de la aplicación.

Podríamos escribir directamente esos valores en el código, pero eso dificultaría mantener configuraciones diferentes para desarrollo y producción.

Para resolver este problema, Vite permite utilizar **variables de entorno**.

## Archivos [.env]{.verbatim} {#archivos-env}

Podemos crear archivos de configuración en la raíz del proyecto:

::: mycode
[Estructura de ficheros]{.title}

``` text
mi-aplicacion/
├── .env
├── .env.development
├── .env.production
├── package.json
├── vite.config.js
└── src/
```
:::

Por ejemplo, el archivo [.env.development]{.configfile} podría contener [VITE_API_URL=http://localhost:3000/api]{.verbatim} mientras que en [.env.production]{.configfile} podría contener [VITE_API_URL=https://api.ejemplo.com]{.verbatim}. De esta forma, podemos utilizar una dirección distinta para la API según el entorno.

En un componente Vue, accederíamos al valor mediante [import.meta.env]{.verbatim}:

::: mycode
[Uso de variables de entorno]{.title}

```vue
<script setup>
const apiUrl = import.meta.env.VITE_API_URL

console.log(apiUrl)
</script>
```
:::

Vite carga los archivos de entorno correspondientes al modo de ejecución. Por defecto, [npm run dev]{.commandbox} utiliza el modo de desarrollo y [npm run build]{.commandbox} utiliza el modo de producción.

También podemos consultar información proporcionada por Vite:

::: mycode
[Uso de variables de entorno]{.title}

```javascript
console.log(import.meta.env.MODE)
console.log(import.meta.env.DEV)
console.log(import.meta.env.PROD)
```
:::

Estas propiedades permiten conocer el modo de ejecución y distinguir entre desarrollo y producción.

## El prefijo [VITE_]{.verbatim} {#prefijo-vite_}

Por defecto, Vite solo expone al código del cliente las variables de entorno que comienzan por el prefijo [VITE_]{.verbatim}. Por ejemplo:

::: mycode
[Variables de entorno]{.title}

``` text
VITE_API_URL=https://api.ejemplo.com
VITE_NOMBRE_APP=Gestor de tareas
DATABASE_PASSWORD=una-clave-secreta
```
:::

En el código del navegador podremos consultar:

::: mycode
[Uso de variables de entorno]{.title}

``` javascript
console.log(import.meta.env.VITE_API_URL)
console.log(import.meta.env.VITE_NOMBRE_APP)
```
:::

Sin embargo, [DATABASE_PASSWORD]{.verbatim} no estará disponible automáticamente mediante [import.meta.env]{.verbatim}.

::: warnbox
El prefijo [VITE_]{.verbatim} no convierte una variable en secreta. Los valores expuestos mediante este mecanismo pueden acabar incorporados al código JavaScript enviado al navegador y, por tanto, ser consultados por cualquier usuario.
:::

Nunca debemos incluir en las variables de entorno del cliente contraseñas de bases de datos, claves privadas, tokens secretos de servicios o credenciales que deban permanecer protegidas.

Si una operación necesita un secreto, debe realizarse en un servidor que controle ese secreto, no directamente en la aplicación Vue.

## Buenas prácticas con las variables de entorno {#buenas-prácticas-variables-entorno}

- Utilizar archivos diferentes para las configuraciones que cambian entre entornos.
- No guardar secretos en variables destinadas al navegador.
- No subir credenciales reales al repositorio.
- Documentar las variables necesarias para ejecutar el proyecto.
- Si se utiliza un archivo [.env.example]{.verbatim}, incluir nombres y valores ficticios, sin credenciales reales.
- Recordar que cambiar una variable de entorno normalmente requiere volver a compilar la aplicación para incorporar el nuevo valor al código generado.


# Configuración de Vite {#configuración-vite}

Vite permite [personalizar](https://vite.dev/config/) el proceso de desarrollo y compilación mediante el archivo [vite.config.js]{.configfile} o, en proyectos configurados con TypeScript, [vite.config.ts]{.configfile}.

Una configuración sencilla puede ser:

::: mycode
[Configuración del fichero vite.config.js]{.title}

``` javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()]
})
```
:::

Vue permite añadir *[plugins](https://vite.dev/plugins/)*, y entre ellos está [@vitejs/plugin-vue]{.verbatim} que hace que Vite procese los componentes de archivo único de Vue, es decir, los archivos [.vue]{.configfile}.

## Configurar la ruta base de publicación {#configurar-ruta-base-aplicación}

Una de las opciones importantes para producción es [base]{.verbatim}. Indica la ruta pública desde la que se servirán los recursos de la aplicación.

Si publicamos la aplicación en la raíz de un dominio, como [https://ejemplo.com/]{.verbatim}, normalmente podemos utilizar la configuración predeterminada.

Sin embargo, si la aplicación se publica en una subruta, como [https://ejemplo.com/mi-aplicacion/]{.verbatim}, debemos configurar esa ruta base:

::: mycode
[Configuración del fichero vite.config.js]{.title}

``` javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  base: '/mi-aplicacion/'
})
```
:::

Esta configuración ayuda a Vite a generar correctamente las rutas a los archivos JavaScript, CSS y otros recursos durante la compilación. Si la ruta base es incorrecta, la página podría cargar el HTML, pero fallar al intentar descargar los recursos de la aplicación.

## Alias para organizar las importaciones {#alias-organizar-importaciones}

También podemos configurar alias para evitar rutas relativas largas. Por ejemplo, en un proyecto con la siguiente estructura:

:::::::::::::: {.columns}
::: {.column width="25%"}

::: {.mycode size=footnotesize}
[Estructura de ficheros]{.title}

``` text
src/
├── components/
├── views/
├── stores/
├── services/
└── main.js
```
:::

:::
::: {.column width="75%" }

::: {.mycode size=footnotesize}
[Configuración vite.config.js]{.title}

``` javascript
import { fileURLToPath, URL } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  }
})
```
:::

:::
::::::::::::::


De esta manera, se ha configurado el alias [@]{.verbatim} para referirnos a la carpeta [src/]{.configdir}. A partir de ese momento, en lugar de escribir:

:::::::::::::: {.columns columnsep=0.5cm}
::: {.column width="53%"}

::: {.mycode size=footnotesize}
[Import ruta relativa]{.title}

``` javascript
import MiComponente 
  from '../../components/MiComponente.vue'
```
:::

:::
::: {.column width="47%" }

::: {.mycode size=footnotesize}
[Import con alias]{.title}

``` javascript
import MiComponente 
  from '@/components/MiComponente.vue'
```
:::

:::
::::::::::::::



El alias mejora la legibilidad y facilita reorganizar los archivos. No es una medida de optimización por sí misma, sino una herramienta para mantener el proyecto organizado.


# Optimización del rendimiento {#optimización-rendimiento}

Una aplicación puede funcionar correctamente y, aun así, ofrecer una experiencia deficiente si tarda demasiado en cargar o necesita demasiados recursos.

Optimizar el rendimiento significa reducir los tiempos de carga y evitar trabajo innecesario en el navegador, sin perjudicar la funcionalidad ni la mantenibilidad del código.

## Reducir el código enviado al navegador {#reducir-código-enviado-navegador}

Durante la compilación, Vite y sus herramientas asociadas procesan el código y pueden eliminar código que no se utiliza, transformar módulos y optimizar los recursos. Este proceso puede reducir el tamaño de los archivos que el navegador necesita descargar.

Sin embargo, el resultado depende de cómo esté construida la aplicación y de las dependencias que utilice. **Añadir muchas librerías innecesarias puede aumentar considerablemente el tamaño final**.

## Cargar solo lo necesario {#cargar-sólo-necesario}

No siempre es conveniente cargar todos los componentes y funcionalidades desde el primer momento. Por ejemplo, una aplicación de gestión puede tener páginas para:

- Inicio.
- Usuarios.
- Productos.
- Informes.
- Configuración.

Si un usuario solo necesita consultar la página de inicio, no siempre es necesario descargar inmediatamente el código exclusivo de los informes o de la configuración. Para resolverlo, podemos utilizar la **[carga diferida](#lazy-loading)** (*lazy loading*), que se desarrolla en los apartados siguientes.

## Optimizar imágenes y otros recursos {#optimizar-imágenes-y-recursos}

Las imágenes pueden representar una parte importante del peso de una aplicación. Algunas medidas recomendables son:

- Utilizar dimensiones adecuadas para el espacio en el que se mostrará cada imagen.
- Comprimir las imágenes antes de publicarlas.
- Utilizar formatos modernos cuando sean compatibles con las necesidades del proyecto.
- Evitar descargar imágenes grandes que después se muestran en un espacio muy pequeño.
- Cargar de forma diferida las imágenes que se encuentran fuera de la zona visible inicial cuando resulte apropiado.

Por ejemplo, una imagen secundaria podría incluir:

::: {.mycode size=footnotesize}
[Carga diferida de imágenes]{.title}

``` html
<img
  src="/imagenes/producto.webp"
  alt="Producto"
  loading="lazy"
>
```
:::

El atributo [loading="lazy"]{.verbatim} permite que el navegador retrase la carga de determinadas imágenes hasta que se aproximen a la zona visible. No suele ser recomendable aplicarlo indiscriminadamente a la imagen principal que el usuario necesita ver inmediatamente.

::: infobox
Estos apuntes en formato HTML hacen uso de [loading="lazy"]{.verbatim} para las imágenes.
:::

## Evitar trabajo reactivo innecesario {#evitar-trabajo-reactivo-innecesario}

También debemos revisar el propio código Vue:

- Evitar crear componentes excesivamente grandes.
- Utilizar [computed()]{.verbatim} para obtener valores derivados de un estado reactivo cuando sea apropiado.
- Evitar cálculos costosos repetidos en las plantillas.
- Utilizar claves estables en las listas renderizadas con [v-for]{.verbatim}.
- No almacenar en el estado reactivo datos que no necesiten reactividad.
- Medir el rendimiento antes de aplicar optimizaciones complejas.

Vue ofrece herramientas para mejorar el rendimiento de determinadas aplicaciones, pero no todas las técnicas son necesarias en todos los proyectos. Primero debemos identificar qué operación está provocando el problema.


# Code splitting {#code-splitting}

El *code splitting*, o división del código, consiste en separar el código de una aplicación en diferentes fragmentos que pueden cargarse de manera independiente. En lugar de generar un único archivo JavaScript muy grande, podemos obtener varios archivos que se descargan cuando son necesarios.

Esta estrategia resulta especialmente útil en aplicaciones con muchas páginas o funcionalidades que no se utilizan todas al mismo tiempo. Imaginemos una aplicación que contiene tres secciones:

::: {.mycode size=footnotesize}
[Componentes de una aplicación]{.title}

``` text
Aplicación
├── Inicio
├── Productos
└── Informes
```
:::

Si todo el código se incluye en un único archivo, el navegador podría tener que descargar también el código de los informes aunque el usuario nunca visite esa página.

Con la división del código, podemos conseguir una distribución semejante a esta:

::: {.mycode size=footnotesize}
[Ficheros finales con *lazy loading*]{.title}

``` text
dist/
├── index.html
└── assets/
    ├── aplicacion.js
    ├── vista-inicio.js
    ├── vista-productos.js
    └── vista-informes.js
```
:::

Los nombres y la cantidad de archivos reales dependen de la compilación. Además, Vite puede agrupar distintos módulos en un mismo fragmento cuando resulte conveniente.

## Importaciones dinámicas {#importaciones-dinámicas}

JavaScript permite cargar módulos mediante [import()]{.verbatim}:

::: {.mycode size=footnotesize}
[Carga de módulos]{.title}

``` javascript
const modulo = await import('./utilidades.js')

modulo.ejecutar()
```
:::

A diferencia de una importación estática convencional, la importación dinámica permite solicitar el módulo de forma asíncrona. Vite reconoce estas importaciones y puede generar fragmentos independientes para los módulos correspondientes.

No debemos confundir el *code splitting* con la eliminación de código innecesario. La eliminación de código no utilizado reduce el contenido final; el *code splitting* organiza ese contenido en fragmentos que pueden cargarse en momentos distintos.


# Lazy loading {#lazy-loading}

El *lazy loading*, o carga diferida, consiste en retrasar la carga de un recurso hasta que realmente se necesita. En Vue 3 podemos utilizar esta técnica, por ejemplo, para cargar páginas de una aplicación cuando el usuario navega hasta ellas.

## Carga diferida de rutas con Vue Router {#carga-diferida-rutas}

Ya se ha visto previamente cómo podemos realizar [*lazy loading* de rutas](#lazy-loading-rutas). En el siguiente ejemplo tenemos una ruta con [import]{.verbatim} estático y otra cargada con *lazy loading*.

::: {.mycode size=footnotesize}
[Carga de rutas]{.title}

``` javascript
import InicioView from '@/views/InicioView.vue'

const routes = [
  { path: '/', component: InicioView },
  {
    path: '/productos',
    component: () => import('@/views/ProductosView.vue')
  },
]
```
:::

Cuando las importaciones son estáticas, dependiendo de cómo se configure la compilación, el código de las vistas puede formar parte de los fragmentos iniciales de la aplicación.

Por otro lado, si se utilizan importaciones dinámicas para cargar cada vista cuando se necesite Vite puede generar fragmentos independientes para las vistas y el navegador los solicita cuando se accede a ellas.

La carga diferida puede mejorar el tiempo de carga inicial, especialmente cuando la aplicación tiene muchas secciones. No obstante, la primera visita a una ruta puede requerir una descarga adicional.

Por eso, debemos utilizarla con criterio: suele ser especialmente útil en páginas secundarias, paneles de administración, informes y secciones poco utilizadas.

## Diferencia entre [import]{.verbatim} e [import()]{.verbatim}

En Vue Router, la forma habitual de declarar una ruta con carga diferida es utilizar una función que devuelva la importación dinámica. En la siguiente tabla se ven las diferencias:

| Importación | Ejemplo | Características |
|---|---|---|
| Estática | `import MiVista from './MiVista.vue'` | Se declara al principio del módulo |
| Dinámica | `import('./MiVista.vue')` | Devuelve una promesa y permite cargar el módulo de forma asíncrona |

Table: Diferencias entre carga estática y dinámica {tablename=yukitblr colspec=X[1,l]X[2,l]X[2,l]}

# Gestión de recursos estáticos {#gestión-recursos-estáticos}

Una aplicación Vue puede necesitar imágenes, iconos, fuentes, documentos y otros archivos que deben publicarse junto al código. Vite ofrece distintas formas de gestionar estos recursos. Es importante conocer la diferencia entre la carpeta [public/]{.configdir} y los archivos que se encuentran dentro de [src/]{.configdir}.

## La carpeta [public/]{.configdir} {#carpeta-public}

Los archivos de [public/]{.configdir} se copian a la raíz del resultado de compilación sin procesarse como módulos. Por ejemplo:

::: {.mycode size=footnotesize}
[Ficheros en public]{.title}

``` text
public/
├── favicon.svg
├── robots.txt
└── documentos/
    └── manual.pdf
```
:::


Después de compilar, estos archivos estarán disponibles en la salida de producción conservando sus rutas relativas a la raíz pública. Podemos referirnos a ellos mediante rutas como:

::: {.mycode size=footnotesize}
[Ficheros en public]{.title}

``` html
<img src="/favicon.svg" alt="Icono">
```
:::

Esta ruta presupone que la aplicación se publica en la raíz del dominio. Si se publica en una subruta, debemos tener en cuenta la configuración [base]{.verbatim} y construir las rutas de acuerdo con ella.

La carpeta [public/]{.configdir} resulta apropiada para archivos que deben conservar un nombre o una ruta concretos, o que no necesitan procesamiento por parte de Vite.

## Recursos dentro de [src/]{.configdir} {#recursos-src}

Los recursos incluidos en [src/]{.configdir} pueden importarse desde los módulos JavaScript o desde los componentes Vue. Vite los procesa durante la compilación y puede generar nombres optimizados para producción. Por ejemplo:

::: {.mycode size=footnotesize}
[Recursos en src]{.title}

``` text
src/
├── assets/
│   └── logo.svg
└── components/
    └── Cabecera.vue
```
:::

Desde el componente podemos importar la imagen:

::: {.mycode size=footnotesize}
[Recursos en src]{.title}

``` vue
<script setup>
import logo from '@/assets/logo.svg'
</script>

<template>
  <header>
    <img :src="logo" alt="Logotipo">
  </header>
</template>
```
:::

Vite gestiona la ruta final del recurso, lo que permite que funcione correctamente con los nombres generados durante la compilación y con la configuración de publicación.

Existen optimizadores ([plugin-image-optimize](https://github.com/FatehAK/vite-plugin-image-optimizer) y [Vite image optimizer](https://github.com/FatehAK/vite-plugin-image-optimizer)) que permiten hacer la optimización de imágenes en el momento de compilar el proyecto.

## Diferencias entre ambos directorios {#diferencias-public-src}

Para ver las diferencias entre ambos directorios está la siguiente tabla:

| [public/]{.configdir} | [src/assets/]{.configdir} |
|---|---|
| Archivos que deben conservar su nombre o ruta | Recursos importados desde componentes o módulos |
| Archivos que no necesitan procesamiento | Recursos que Vite puede procesar |
| Ejemplos: [robots.txt]{.configfile}, documentos descargables | Ejemplos: imágenes de componentes, iconos importados |

No existe una única ubicación correcta para todos los archivos. Debemos escogerla en función de cómo se utilizan y de si necesitamos que Vite los procese.


# Despliegue de una SPA {#despliegue-spa}

Una SPA (*Single Page Application*) es una aplicación web que actualiza gran parte de su contenido mediante JavaScript sin solicitar una página HTML completamente nueva para cada navegación interna.

Vue Router permite navegar entre las vistas de una SPA. Sin embargo, este comportamiento plantea algunas consideraciones al publicar la aplicación.

## Pasos generales del despliegue {#pasos-generales-despliegue}

Un proceso habitual es el siguiente:

1. Comprobar que la aplicación funciona correctamente en desarrollo.
2. Configurar las variables de entorno de producción.
3. Revisar las rutas y los recursos estáticos.
4. Ejecutar [npm run build]{.commandbox}.
5. Comprobar la versión generada con [npm run preview]{.commandbox}.
6. Publicar el contenido de [dist/]{.configdir} en un alojamiento compatible.
7. Verificar la aplicación desde el dominio público.

Algunas plataformas de despliegue pueden ejecutar la compilación automáticamente al detectar cambios en un repositorio Git (como se verá en el apartado [despliegue en GitHub](#despliegue-en-github)). En ese caso, debemos configurar correctamente el comando de compilación y la carpeta que contiene los archivos generados.

::: warnbox
No debemos confundir la carpeta raíz del proyecto con la carpeta de salida. El servidor necesita los archivos generados, no el código fuente completo para compilarlo de nuevo en cada visita.
:::


## Alojamiento estático frente a servidor backend {#alojamiento-estático-vs-backend}

Una aplicación Vue compilada puede publicarse en un alojamiento estático porque el navegador ejecuta el código JavaScript.

Sin embargo, si la aplicación necesita autenticación, acceso a una base de datos o lógica que debe mantenerse privada, esas operaciones suelen corresponder a un backend.

La arquitectura puede representarse así:

![Arquitectura SPA](img/vuejs/arquitectura.svg){width=80%}

El servidor estático entrega la aplicación, mientras que el backend procesa las operaciones que requieren lógica de servidor o acceso protegido a los datos.

No es necesario que la aplicación Vue y la API estén alojadas en el mismo servidor, aunque debemos configurar correctamente sus direcciones, la autenticación y las políticas de acceso entre orígenes cuando corresponda.


# Problemas habituales al desplegar Vue Router {#problemas-habituales-desplegar-router}

Uno de los errores más frecuentes al publicar una SPA es que la página principal funciona, pero al recargar una ruta interna aparezca un error ***404 Not Found***. Por ejemplo, una aplicación puede funcionar al navegar desde [https://ejemplo.com/]{.verbatim} hasta [https://ejemplo.com/productos]{.verbatim}, pero si el usuario introduce directamente la segunda dirección o recarga esa página, el servidor podría devolver un error.


Cuando utilizamos Vue Router con el modo de historial HTML5, la navegación interna se gestiona en el navegador. Al pulsar un enlace de la aplicación, Vue Router cambia la vista sin que el navegador tenga que solicitar un nuevo documento HTML completo.

Sin embargo, al introducir directamente una dirección o recargarla, el navegador solicita esa ruta al servidor web. Por ejemplo, el servidor recibe una petición para [GET /productos]{.verbatim} el servidor intenta encontrar un archivo o directorio físico llamado [productos]{.verbatim} y no lo encuentra, puede responder con un error **404**. El servidor no sabe automáticamente que esa ruta corresponde a una vista gestionada por Vue Router.

## Configurar el *fallback* a [index.html]{.configfile} {#configurar-fallback-index}

En muchos alojamientos estáticos debemos configurar una regla de reescritura (*rewrite*) o un mecanismo equivalente para que las rutas de la SPA que no correspondan a archivos reales se resuelvan mediante [index.html]{.configfile}.

<!-- 
TODO: hacer imagen par esto?

FIXME: añadir configuración para Apache y/o nginx

El flujo sería el siguiente:

~~~text
Petición a /productos
          |
          v
¿Existe un archivo real en esa ruta?
          |
     +----+----+
     |         |
    Sí         No
     |         |
     v         v
Entregar     Entregar
el archivo   index.html
                |
                v
         Vue Router interpreta
         la ruta /productos
~~~ -->

Esta regla debe configurarse según las características del alojamiento utilizado. No existe una configuración universal válida para todos los servidores.

Es importante que el fallback no impida servir correctamente archivos reales, como imágenes, hojas de estilo o archivos JavaScript. Tampoco debe ocultar errores de recursos que deberían existir.

## Alternativa: modo de historial basado en hash {#alternativa-historial-hash}

Vue Router también permite utilizar rutas con el carácter [#]{.verbatim}, por ejemplo [https://ejemplo.com/#/productos]{.verbatim}. En este modo, la parte posterior a [#]{.verbatim} no se envía al servidor como parte de la ruta de la petición HTTP. Por eso, puede simplificar el despliegue en determinados alojamientos estáticos que no permiten configurar reglas de reescritura. Sin embargo, las URL son diferentes de las rutas limpias del modo de historial HTML5.

Siempre que el alojamiento lo permita, suele ser preferible configurar correctamente el fallback para mantener rutas como [/productos]{.verbatim}. El modo hash es una alternativa válida cuando las limitaciones del servidor lo justifican.

## Otros errores frecuentes {#otros-errores-frecuentes}

A continuación otros posibles errores que pueden suceder tras realizar el despliegue:

- **La página aparece sin estilos.**: Puede deberse a una ruta base incorrecta, a recursos que no se han publicado o a errores al cargar los archivos CSS.
- **La aplicación funciona en desarrollo, pero falla al publicarla.**: Debemos revisar las variables de entorno, las rutas de los recursos, las peticiones a la API y los mensajes de la consola del navegador.
- **Las peticiones a la API fallan.**: Puede que la URL de la API sea incorrecta, que el servidor no esté disponible, que existan problemas de autenticación o que la configuración CORS no permita la petición desde el origen de la aplicación.
- **Una funcionalidad sigue utilizando una configuración antigua.**: Podemos estar viendo una versión almacenada en caché. Debemos comprobar qué archivos está cargando el navegador y cómo está configurada la caché del servidor.


# Seguridad básica en aplicaciones Vue {#seguridad-básica-vue}

Que una aplicación se ejecute en el navegador no significa que sus datos o su código estén protegidos frente a los usuarios. Todo lo que el cliente recibe puede inspeccionarse y, en muchos casos, modificarse.

::: warnbox
La seguridad debe tenerse en cuenta desde el diseño de la aplicación y no únicamente durante el despliegue.
:::

## No confiar en el código del cliente {#no-confiar-código-cliente}

Un usuario puede modificar el estado de Vue, alterar peticiones HTTP o ejecutar código desde las herramientas de desarrollo del navegador. Por tanto, no debemos utilizar las comprobaciones del cliente como única medida de seguridad.

Por ejemplo, ocultar un botón de administración a los usuarios normales mejora la interfaz, pero no impide que alguien intente llamar directamente a la API de administración.

:::errorbox
El backend debe comprobar los permisos en cada operación protegida.
:::

## Cuidado con [v-html]{.verbatim} {#cuidado-con-v-html}

Vue escapa automáticamente el texto interpolado en una plantilla para evitar que se interprete como HTML. Por ejemplo:

:::::::::::::: {.columns}
::: {.column width="50%"}

::: {.mycode size=footnotesize}
[Variable "escapada"]{.title}

``` vue
<template>
  <p>{{ comentario }}</p>
</template>
```
:::

:::
::: {.column width="50%" }

::: {.mycode size=footnotesize}
[[v-html]{.verbatim} interpreta"]{.title}

``` vue
<template>
  <div v-html="contenido"></div>
</template>
```
:::

:::
::::::::::::::


Si [comentario]{.verbatim} contiene etiquetas HTML, se mostrarán como texto en lugar de interpretarse como elementos HTML. En cambio, [v-html]{.verbatim} inserta contenido como HTML, por lo que si  [contenido]{.verbatim} procede de una fuente no confiable, puede introducir riesgos de seguridad, como ataques [XSS](https://es.wikipedia.org/wiki/Cross-site_scripting) (*Cross-Site Scripting*).

Debemos evitar utilizar [v-html]{.verbatim} con contenido no confiable. Si necesitamos mostrar HTML proporcionado por usuarios u otras fuentes externas, debemos aplicar una estrategia de [sanitización](https://en.wikipedia.org/wiki/HTML_sanitization) adecuada antes de insertarlo.

## No incluir secretos en el frontend {#no-incluir-secretos}

Las variables de entorno expuestas al código del cliente no son secretas. Tampoco lo son las claves incorporadas directamente en el código fuente o en los archivos compilados. Nunca debemos incluir en la aplicación Vue:

- Contraseñas de bases de datos.
- Claves privadas de servicios.
- Credenciales administrativas.
- Tokens que otorguen privilegios que no deban estar disponibles al usuario.

Las claves públicas diseñadas expresamente para utilizarse en el navegador son un caso diferente, pero sus permisos y restricciones deben configurarse correctamente.

## Utilizar HTTPS {#utilizar-https}

La aplicación y sus servicios deben utilizar HTTPS siempre que sea posible. Este protocolo cifra las comunicaciones entre el navegador y el servidor y ayuda a protegerlas frente a la interceptación o modificación durante el transporte.

También debemos comprobar que las direcciones de las APIs utilizadas en producción son correctas y que no se envían datos sensibles a destinos no confiables.

## Otras medidas recomendables {#otras-medidas-recomendadas}

A continuación otras medidas a tener en cuanto durante el desarrollo:

- Mantener actualizadas las dependencias del proyecto.
- Revisar los avisos de seguridad de las librerías utilizadas.
- Validar los datos recibidos tanto en el cliente como en el servidor.
- No confiar en que una ruta protegida en Vue Router impida el acceso a los datos.
- Evitar mostrar mensajes técnicos sensibles a los usuarios finales.
- Comprobar los permisos en el backend.
- No almacenar información sensible innecesaria en [localStorage]{.verbatim}.
- Revisar las políticas [CORS](https://es.wikipedia.org/wiki/Intercambio_de_recursos_de_origen_cruzado) y la gestión de sesiones cuando la aplicación utiliza una API.

::: warnbox
La seguridad no depende únicamente de Vue. También intervienen el servidor, la API, la autenticación, el almacenamiento y la configuración del alojamiento.
:::

# Despliegue en GitHub Pages (con GitHub Action) {#despliegue-en-github}

[GitHub](https://github.com/) permite hospedar un sitio web partiendo de un repositorio GitHub. Hay que tener en cuenta que sólo permite contenido estático, enfocado a páginas webs personales o webs de documentación de los proyectos. Normalmente se usa con [Jekyll](https://jekyllrb.com/docs/pages/) para crear blogs personales, [MkDocs](https://www.mkdocs.org/) o [Sphinx](https://www.sphinx-doc.org/en/master/index.html) para documentación.

Estos sistemas, al igual que sucede con un proyecto Vue, debe ser "compilado" para generar la web estática. Para ello están las [GitHub Actions](https://github.com/features/actions), que permiten realizar distintas acciones con nuestro repositorio de GitHub. Está enfocado como sistema **CI/CD** (*continuous integration and continuous delivery*, integración continua y entrega continua), para automatizar compilación, pruebas y despliegue.

Como Vue se ejecuta en el navegador, es un buen ejemplo para automatizar este proceso usando GitHub Actions, que compilará y desplegará la aplicación cada vez que actualicemos el repositorio.

## *Workflows* {#workflows}

Un *workflow* es un conjunto de tareas automatizadas que GitHub ejecuta cuando se produce un evento, como subir cambios al repositorio. En nuestro caso, el workflow instalará las dependencias, compilará el proyecto Vue y publicará el contenido de [dist/]{.configdir} en GitHub Pages.

Los *workflows* se definen mediante archivos YAML situado en la carpeta [.github/workflows/]{.configdir}. Para utilizarlo, debemos activar GitHub Pages en la configuración del repositorio y seleccionar **GitHub Actions** como método de despliegue.

![Activar GitHub Pages](img/vuejs/github-pages.png){width=60% framed=true}

## Ejemplo de workflow para un proyecto Vue {#ejemplo-workflow-vue}

En primer lugar, si el proyecto se va a publicar en una dirección como [https://usuario.github.io/mi-proyecto/]{.verbatim}, debemos configurar la ruta base en [vite.config.js]{.configfile}:

::: {.mycode size=footnotesize}
[Modificar configuración de Vite]{.title}

``` javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  base: '/mi-proyecto/'
})
```
:::


Debemos sustituir [mi-proyecto]{.verbatim} por el nombre real del repositorio. Si se publica en la raíz de un dominio personal o en un repositorio cuyo nombre sea [usuario.github.io]{.verbatim}, normalmente utilizaremos [base: '/']{.verbatim}.

A continuación, creamos el archivo [.github/workflows/deploy.yml]{.configfile} con el siguiente contenido:

::: {.mycode size=footnotesize}
[Workflow]{.title}

``` yaml
name: Desplegar Vue en GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar el repositorio
        uses: actions/checkout@v7

      - name: Configurar Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - name: Instalar dependencias
        run: npm ci

      - name: Compilar la aplicación
        run: npm run build

      - name: Configurar GitHub Pages
        uses: actions/configure-pages@v5

      - name: Preparar los archivos
        uses: actions/upload-pages-artifact@v5
        with:
          path: dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Publicar en GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```
:::


Este workflow se ejecuta al subir cambios a la rama [main]{.verbatim} o manualmente desde GitHub Actions. Instala las dependencias con [npm ci]{.commandbox}, compila la aplicación y publica el contenido de [dist/]{.configdir}. Para que funcione, el proyecto debe tener un archivo [package-lock.json]{.configfile} actualizado y los scripts necesarios en [package.json]{.configfile}.

Por último, en el repositorio de GitHub debemos entrar en **Settings → Pages** y seleccionar **GitHub Actions** como método de despliegue. Cuando el workflow termine correctamente, la aplicación estará disponible en la dirección pública que indique GitHub.

![GitHub Action terminado](img/vuejs/github-pages-deployed.png){width=80% framed=true}


Si utilizamos Vue Router con el modo de historial HTML5, debemos tener en cuenta que GitHub Pages no permite [configurar libremente un fallback](#configurar-fallback-index) a [index.html]{.configfile}, por lo que recargar directamente una ruta interna puede producir un error **404**.

::: errorbox
GitHub Pages no permite configurar el fallback a [index.html]{.configfile}. Puede que tengamos errores 404
:::



<!-- TODO: hacer lo mismo para gitlab -->
