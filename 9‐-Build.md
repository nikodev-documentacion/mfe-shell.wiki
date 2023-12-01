### Deploy

Al igual que en la app del parcel debemos tener algunas consideraciones a la hora de desplegar nuestro proyecto.

Es por esto que al utilizar RRDv6.4 haremos algunas modificaciones para exponer nuestras rutas y recursos.

```js
import { defineConfig, loadEnv } from "vite";
import federation from "@originjs/vite-plugin-federation";
import react from "@vitejs/plugin-react-swc";

export default defineConfig(({ mode }) => {
  Object.assign(process.env, loadEnv(mode, process.cwd(), ""));

  return {
    plugins: [
      react(),
      federation({
        name: "mfe-shell",
        filename: "mfe-shell-entry.js",
        shared: ["react", "react-dom", "@emotion/react"],
        remotes: {
          "mfe-parcel": process.env.VITE_PARCEL_URL,
        },
      }),
    ],
    build: {
      modulePreload: false,
      target: "esnext",
      minify: false,
      cssCodeSplit: false,
    },

    base: process.env.VITE_BASENAME,
  };
});

```

![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/hosting/basename.png?raw=true)


![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/hosting/reload.png?raw=true)


Asi con esta configuración estaremos haciendo referencia al basename, al módulo federado y 
dejaremos configurado el redireccionamiento en caso de refrescar la página.
Si necesitamos exponer algun modulo desde el App Shell debemos recordar configurar headers para evitar erro de cors.


[App Shell](https://mf-shell.onrender.com/)


![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/hosting/render.png?raw=true)
 

