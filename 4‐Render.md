### Declaración del módulo remoto

Como estamos trabajando con declaración de tipos, 
debemos declarar el modulo importado para que TS no nos arroje un error 
a la hora de llamar el componente remoto. 
Es por esto que en el archivo vite-env.d.ts vamos a declarar las siguientes lineas:

```
/// <reference types="vite/client" />

declare module "mfe-parcel/ParcelTest";

```

***

### Error Bundary

Debemos tener una manera de manejar los errores de render ante la posibilidad de que el recurso falle o no se encuantre disponible.
Para esto haremos uso de **react-error-boundary** en el directorio **components** tenemos un componente reutilizable que nos brinda 
la posibilidad de manejar dicho error con un fallback, el cual no será mas que una tarjeta que acuse que el recurso no se encuentra 
disponible.








 





