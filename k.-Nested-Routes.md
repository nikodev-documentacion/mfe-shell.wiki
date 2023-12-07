### Inicio

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/nested-route)

***

- Comenzaremos escalando nuestro App-Shell para que sea capaz de exponer el CardContainer **component** (ver archivo)
- Exponemos el componente en el archivo vite.config.js, el cual se ha exportado por default.
```
    ....
        exposes: {
          "./CardContainer": "./src/components/CardContainer",
        },
    
    ....

```

[mf-auth](https://github.com/pmNiko/mf-auth)


### Refactor en mfe-parcel

- Bien realicemos la misma configuración en mfe-parcel 
[ver enlace](https://github.com/pmNiko/mfe-parcel/tree/remote-components)




