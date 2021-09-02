# Flujo de trabajo para desarrollo de la API Artline

1. Definición de los Requerimientos del proyecto Artline
   1. [Historias de usuario](https://github.com/14030598/bedu-team10-arte/wiki/Historias-de-usuario)
   1. Casos de uso
   1. Mongodb (noSQL) para red social

1. Definición de clases para bd
   - Usuario
   - Imagen-post-arte     *

1. 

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
│   └───post-arte.js  *
├───models/
│   ├───Usuario.js
│   ├───otro
│   ├───otro
│   ├───otro
│   └───Post-arte.js   *
├───routes/
│   ├───index.js
│   ├───usuarios.js
│   ├───otro
│   ├───otro
│   └───post-arte.js   *
├───.gitignore
├───app.js
├───package-lock.json
└───package.json
```
1. Instalación de dependencias <img height="32" width="32" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/npm.svg" style="color: #FFFFFF" />

<span style="color:blue">some *This is Blue italic.* text</span>

- Instalar las dependencias `express` y `body-parser` con el comando `npm i express body-parser`
- Instalar la dependencia `nodemon` de manera global con el comando `npm i -g nodemon`

1. Creación de scripts 
- Para desarrollo `"dev": "nodemon ./app.js"`
- Para producción `"start": "node ./app.js"`

1. Creación de app.js 

_Que se encargará de contener el código principal para levantar el servidor con express_