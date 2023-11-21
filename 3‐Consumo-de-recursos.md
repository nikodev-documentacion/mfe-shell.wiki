### Creación del proyecto

- Para crear la estructura principal del proyecto utilizaremos vite. 
- La tecnología a utilizar será React JS con Typescript.

```
    $ yarn create vite mfe-shell --template react-swc-ts
```
_Esto crea la estructura básica del proyecto_

- Una vez en este punto abrimos el proyecto en el IDE e instalamos dependencias.
- Es una buena idea comprobar que se renderea correctamente.

_Ya tenemos un inicio...

***

### Instalación de dependencias
lo mantendremos sencillo por el momento para enfocarnos en el consumo y rendereo del recurso remoto.

```
  "dependencies": {
   ....
    "@originjs/vite-plugin-federation": "^1.2.2",
    "react-error-boundary": "^4.0.4"
  }
```

***

### vite.config.js


```
import federation from "@originjs/vite-plugin-federation";
import react from "@vitejs/plugin-react-swc";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [
    react(),
    federation({
      name: "mfe-shell",
      remotes: {
        "mfe-parcel": "http://localhost:5001/assets/mfe-parcel-entry.js",
      },
      shared: ["react", "react-dom"],
    }),
  ],

  build: {
    modulePreload: false,
    target: "esnext",
    minify: false,
    cssCodeSplit: false,
  },
  base: "/mfe-shell/",
});

```
_Directiva encargada de declarar la busqueda del recurso_

 remotes: {
        "mfe-parcel": "http://localhost:5001/assets/parcel.js",
      },

- mfe-parcel -> _representa el nombre con el cual se reconoce el recuso remoto_
- \<url\> -> _representa el link de busqueda del recurso_

***

_Esto nos da la base para poder comenzar a trabajar con el proyecto, ahora pasaremos a configurar el render._










