# Flujo de trabajo para desarrollo de la API Artline

1. Definición de los Requerimientos del proyecto Artline
   1. [Historias de usuario](https://github.com/14030598/bedu-team10-arte/wiki/Historias-de-usuario)
   1. [Casos de uso](https://github.com/14030598/bedu-team10-arte/blob/master/assets/diagramaCasosUso.png)
   1. Mongodb (noSQL) para guardar los datos

1. Definición de entidades/clases
   - Usuario artista
   - Usuario moderador
   - Usuario sin cuenta
   - Publicación

1. Tecnologías a utilizar
   - nodejs _con etiqueta_
   - npm
   - mongodb
   - mongoose

1. Estructura de carpetas en vista árbol

    ```bash
    /
    ├───config/
    │   ├───config.js
    │   ├───helpers.js
    │   ├───database.js
    │   └───connection.js
    ├───controllers/
    │   ├───usuarios.js
    │   └───publicaciones.js
    ├───models/
    │   ├───Usuario.js
    │   ├───Usuario_moderador.js
    │   ├───Usuario_sin_cuenta.js
    │   ├───otro
    │   └───Publicacion.js
    ├───routes/
    │   ├───index.js
    │   ├───usuarios.js
    │   ├───otro
    │   ├───otro
    │   └───publicaciones.js
    ├───.gitignore
    ├───app.js
    ├───package-lock.json
    └───package.json
    ```
1. Instalación de dependencias <img height="16" width="16" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/npm.svg" />
    - Instalar las dependencias `express` y `body-parser` con el comando `npm i express body-parser`
    - Instalar la dependencia `nodemon` de manera global con el comando `npm i -g nodemon`

1. Creación de scripts 
    - Para desarrollo `"dev": "nodemon ./app.js"`
    - Para producción `"start": "node ./app.js"`

1. Creación de archivos
    - app.js 
        _Que se encargará de contener el código principal para levantar el servidor con express_
    - .gitignore
        _Que se encargará de evitar subir las carpetas no indispensables a git_