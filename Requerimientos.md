
# Requerimientos
 _Definan en equipo cuál sera la temática de su proyecto: **Red Social para Artistas**_

_Definan los requerimientos del proyecto, así como su estructura, es decir, respondan las preguntas:_

- ¿Qué espero que haga el proyecto?
  * **Es una base de datos para una red social enfocada al ámbito artístico, se espera que los artistas ingresen para hacer comunidad. Y compartir sus obras. Esta base de datos funcionará para guardar la información de log-in de cada uno de los usuarios.**


- ¿Qué tipos de usuario tendrá nuestro sistema?
   * Moderador(admin) y Artista

- ¿Qué acciones puede realizar cada usuario?
   * El moderador/admin tiene permisos para activar, desactivar o eliminar una cuenta de artista. También puede eliminar comentarios o publicaciones que considere negativos.
   * El artista puede registrarse en la plataforma Artline para tener acceso a publicar, llenar/modificar su biografía, dar likes, comentar, guardar en bookmarks y eliminar su cuenta.

- ¿Qué información se necesita?
   * Usuario
   * Contraseña
   * Tipo de cuenta (moderador o artista)
   * Texto de biografía
   * Cantidad de publicaciones (obras)

- ¿Cuáles son las principales entidades?
    * Usuarios(artistas)
    * Moderadores
    * Obras

- ¿Qué características tiene cada entidad?
    * Artistas: usuario, contraseña, nombre, número de seguidores, texto de biografía, cantidad de publicaciones.
    * Moderador: usuario, contraseña, nombre.
    * Publicación: nombre, descripción, link (de imagen, video, audio o gif), comentarios, número de likes, número de compartidas, número de bookmarks.

- ¿Qué funcionalidades tiene cada entidad?
    * Artistas: crear su cuenta,publicar arte, comentar, dar likes, guardar publicaciones ajenas en sus bookmarks, escribir/editar su biografía, desactivar su cuenta, eliminar su cuenta, seguir.
    * Moderador: puede activar, desactivar o eliminar una cuenta de artista. También puede eliminar comentarios o publicaciones que considere negativos.

_ Utilicen [historias de usuario](https://github.com/14030598/bedu-team10-arte/wiki/Historias-de-usuario) para ayudarte a responder las preguntas del inciso anterior.

Artistas
   1. Como artista quiero poder hacer una cuenta en la plataforma para poder interactuar con otros y subir mis obras.
   1. Como artista quiero poder subir mi arte para que otros lo vean e interactúen con él
   1. Como artista quiero poder comentar en las publicaciones para expresar mi opinión
   1. Como artista quiero poder dar like a publicaciones para expresar mi agrado.
   1. Como artista quiero poder guardar publicaciones ajenas en mis bookmarks para poder verlas de nuevo en el futuro.
   1. Como artista quiero poder escribir y modificar el texto de mi biografía para que refleje quién soy.
   1. Como artista quiero poder desactivar mi cuenta si estoy inconforme con ella para poder reactivarla en el futuro si así lo deseo.
   1. Como artista quiero poder eliminar mi cuenta si estoy inconforme con ella para no volver a activarla nunca más.
   1. Como artista quiero poder descubrir artistas nuevos para seguirlos y estar al tanto de sus creaciones.

Moderadores
   1. Como moderador quiero poder activar las cuentas de los usuarios para que éstos puedan utilizarlas.
   1. Como moderador quiero poder desactivar las cuentas de los usuarios para que éstos puedan volver a utilizarlas en el futuro si así lo desean.
   1. Como moderador quiero poder eliminar las cuentas de los usuarios para que éstos no puedan volver a utilizarlas.
   1. Como moderador quiero poder eliminar comentarios que considere negativos de los usuarios para que no aparezcan listados en las publicaciones.
   1. Como moderador quiero poder activar las publicaciones que considere negativas de los usuarios para que no aparezcan listadas en la red social.



_ Definan en JavaScript las clases que representen cada entidad de su proyecto.

> Crear un repositorio en Git de su proyecto, en donde se debe de subir todo el código.