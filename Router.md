### Router de la App

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/router)

***


### Plantilla de estilos

Primeramente instalamos MUI y el CDN de iconos.

`yarn add @mui/material @emotion/react @emotion/styled`

Agregamos el CDN de iconos en el index.html

`<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/icon?family=Material+Icons"
/>`

En el App.tsx probamos el acceso a los componentes de MUI

`        <Button>Click Me!</Button>
        <Icon>star</Icon>`


***


### React Router Dom 

[Página Oficial](https://reactrouter.com/en/main)

Comenzamos armando la estructura base del enrutador

```
import { Suspense, lazy } from "react";
import { createBrowserRouter } from "react-router-dom";
import { CircularProgress } from "@mui/material";
import { PublicLayout, SupportLayout } from "../layout";
import { errorLoader, loaderItemsMenu } from "../loaders";
import { HomePage } from "../pages";

const ErrorPage = lazy(() => import("../pages/ErrorPage"));
const ParcelTest = lazy(() => import("../pages/ParcelTest"));

export const router = createBrowserRouter(
  [
    {
      path: "/",
      loader: loaderItemsMenu,
      element: <PublicLayout />,
      errorElement: <SupportLayout />,
      children: [
        {
          index: true,
          loader: loaderItemsMenu,
          element: <HomePage />,
        },
        {
          path: "parcel",
          element: (
            <Suspense fallback={<CircularProgress />}>
              <ParcelTest />
            </Suspense>
          ),
        },
        {
          path: "jsonplaceholder/",
          children: [],
        },
        {
          path: "error-page",
          loader: errorLoader,
          element: (
            <Suspense fallback={<CircularProgress />}>
              <ErrorPage />
            </Suspense>
          ),
        },
      ],
    },
  ],
  {
    basename: "/mfe-shell",
  }
);

```
_La propiedad basename brinda la posibilidad de colocar los distribuibles dentro de un subdirectorio en el servidor de web. Tal como apache o nginx._


### Manejo de errores

- Bien en este punto tenemos dos tipos de manejo de errores 
   1. A nivel de página con el Layout de soporte.
   2. A nivel de componente con componente wrapper de error bundary.
   3. Ambos renderean la tarjeta de **recurso en mantenimiento**.
- Asi mismo el menú se arma a partir de un objeto json por lo que podriamos facilmente reemplazarlo por un fetching de datos 
para traer dicha información desde el backend. 
- El menu solo brinda los links de acceso a los recurso de la página. 

***

### Enrutador

- Usaremos un Layout en común para todas las páginas, haciendo uso del componente Slot, de esta mamera solo estaremos afectando 
 el main por el momento.
- La carga de dichas páginas será de manera lazy.
- Loaders de carga. Nos encontramos cons dos loaders:
  1. loaderItemsMenu: este simula la petición de datos del menú.
  2. errorLoader: genera un error en la petición de datos.
- Por último tenemos las primeras páginas del App Shell:
  1. HomeOage: será el index de la app. Esta se encarga de mostrar todos los items accesibles en formato de mini tarjetas.
     Los datos al igual que el menu los obtiene previamente a travéz del loader. En dichos componentes se debe utilizar el 
     hook useLoaderData() propio de **rrd**.
  2. ParcelTest: renderera el parcel de prueba con el que hemos venido trabajando. En una segunda card vamos a capturar la 
     emisión de eventos con un listener para exponer una de las estrategias para compartir estados entre los componentes remotos.
  3. ErrorPage: esta hace el llamado previo a **errorLoader** para desmostrar como actua el Layout de soporte.
  4. Por último tenemos la ruta de **jsonplaceholder/** con el children de rutas vacio, en este caso también actuará el Layout de soporte.

***

### Screenshots

![](https://github.com/pmNiko/mfe-shell/blob/router/images/router-screenshot.png?raw=true)

![](https://github.com/pmNiko/mfe-shell/blob/router/images/router-parcel-error.png?raw=true)

![](https://github.com/pmNiko/mfe-shell/blob/router/images/router-page-error.png?raw=true)












