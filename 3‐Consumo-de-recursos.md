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



