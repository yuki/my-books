
# Lista de comprobación antes de publicar {#lista-comprobación-antes-publicar}

Antes de desplegar una aplicación Vue 3, sirva la siguiente lista para realizar una comprobación básica. A medida que evolucione la aplicación, convendría añadir nuevos apartados.

## Compilación y configuración {#compilación-configuración}

- [ ] La aplicación funciona correctamente en desarrollo.
- [ ] Se han configurado las variables de entorno de producción.
- [ ] No se han incluido secretos en el código del cliente.
- [ ] [npm run build]{.commandbox} finaliza correctamente.
- [ ] Se ha comprobado la carpeta [dist/]{.configdir}.
- [ ] Se ha probado la compilación mediante [npm run preview]{.commandbox}.

## Rendimiento y recursos {#rendimiento-recursos}

- [ ] Se han eliminado dependencias innecesarias.
- [ ] Se han revisado las imágenes y otros recursos pesados.
- [ ] Se ha valorado la carga diferida de las vistas secundarias.
- [ ] Las rutas a los recursos son correctas.
- [ ] La aplicación funciona con la ruta base prevista para el despliegue.

## Navegación y API {#navegación-api}

- [ ] Las rutas de Vue Router funcionan correctamente.
- [ ] Se puede recargar una ruta interna sin obtener un error **404**.
- [ ] Las peticiones a la API utilizan la dirección de producción.
- [ ] Se gestionan los errores de conexión.
- [ ] Se comprueban los permisos en el backend.

## Seguridad {#seguridad-comprobación}

- [ ] No se insertan datos no confiables mediante [v-html]{.verbatim}.
- [ ] La aplicación utiliza HTTPS.
- [ ] No se exponen contraseñas ni claves privadas.
- [ ] Se han revisado las dependencias.
- [ ] La validación importante se realiza también en el servidor.

