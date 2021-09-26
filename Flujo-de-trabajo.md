# Flujo de trabajo para desarrollo de la API Artline

1. Definición de los Requerimientos del proyecto Artline
   1. [Historias de usuario](https://github.com/14030598/bedu-team10-arte/wiki/Historias-de-usuario)
   1. [Casos de uso](https://github.com/14030598/bedu-team10-arte/blob/master/assets/diagramaCasosUso.png)
    <img src="https://github.com/14030598/bedu-team10-arte/blob/master/assets/diagramaCasosUso.png" alt="Logo artline" width="200px" height="200px">

   1. Definición de entidades
   1. Mongodb(noSQL) para guardar los datos


1. Definición de entidades/clases
   - Usuario
   - Publicación
   - Comentario

1. Tecnologías a utilizar
   - git <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/git.svg" />
   - github <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/github.svg" />
   - nodejs <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/nodedotjs.svg" />
   - npm <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/npm.svg" />
   - mongodb <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/mongodb.svg" />
   - express <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/express.svg" />
   - mongoose <img height="32" width="32" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRSq8GBXqC63Es-zG_cX5jzE4TyPI3TlxE_hg&usqp=CAU" />

1. Estructura de carpetas en vista árbol

    ```bash
    /
    ├───config/
    │   ├───index.js
    │   ├───passport.js
    │   └───variablesBD.js
    ├───controllers/
    │   ├───comentarios.js
    │   ├───publicaciones.js
    │   └───usuarios.js
    ├───models/
    │   ├───Comentario.js
    │   ├───Publicacion.js
    │   └───Usuario.js
    ├───routes/
    │   ├───auth.js
    │   ├───index.js
    │   ├───comentarios.js
    │   ├───publicaciones.js
    │   └───usuarios.js
    ├───.gitignore
    ├───app.js
    ├───package-lock.json
    └───package.json
    ```
1. Instalación de dependencias con <img height="16" width="16" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/npm.svg" /> desde la terminal
    - Instalar las dependencias `express` y `body-parser` con el comando
 
      `npm i express body-parser`

    - Instalar la dependencia `nodemon` de manera global con el comando 

      `npm i -g nodemon`

    - Instalar `mongoose` con el comando 

      `npm i mongoose`

    - Instalar las dependencias para seguridad `crypto jsonwebtoken passport jwt` con el comando 

      `npm i crypto jsonwebtoken passport passport-local express-jwt mongoose-unique-validator`

1. Creación de scripts 
    - Para desarrollo 
      
      `"dev": "nodemon ./app.js"`

    - Para producción 
      
      `"start": "node ./app.js"`

1. Creación de archivos
    - `app.js` _Que se encargará de contener el código principal para levantar el servidor con express_
    - `.gitignore` _Que se encargará de evitar subir las carpetas no indispensables a git_

1. Creación de cluster en Atlas para mongodb
    -aqui va el proceso

1. Uso
    ![uso](https://github.com/14030598/bedu-team10-arte/blob/master/assets/usage.gif)