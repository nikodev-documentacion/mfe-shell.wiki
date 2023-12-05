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


***

### Punto intermedio

En el directorio parcel se realiza el llamado al parcel de manera lazy.
Esto nos retorna un **LazyExoticComponent** el cual vamos a pasar como parametro de nuestro 
componente encargado de manejar errores de render. 
Si todo sale bien nos retorna el parcel de lo contrario retornará 
la tarjeta de recurso no disponible.
De esta manera si el módulo remoto sufre aalgun error el resto de nuestra app seguira funcionando sin mayores inconvenientes.

***

### Objetivo

Finalmente llegamos al objetivo de esta implementación. 
Vamos a llamar al parcel para inyectarlo en el cuerpo de nuestro App Shell.

```
    import { Suspense, useEffect, useState } from "react";
    import Parcel from "./parcels/ParcelTest";

    ..........
      // uso de Suspense ya que el componente es asincónico
      <Suspense fallback={<div>Cargando...</div>}>
        <div style={{ marginTop: "-4em" }}>
          <Parcel />
        </div>
      </Suspense>

   ..........

```
Y de estamanera ya podemos pasar a la puesta en marcha. 
Ponemos a correr el parcel con **$ yarn deploy** y el App Shell con **$ yarn dev**
Accedemos a la url que nos brinda y podremos ver el render del parcel dentro de nuestro layout.


***







 





