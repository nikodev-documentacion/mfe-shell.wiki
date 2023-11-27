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

export const router = createBrowserRouter([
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
]);


```

