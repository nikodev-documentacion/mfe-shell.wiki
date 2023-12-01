### Paginas complementarias

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/pages)

***

### Paso intermedio

Este será un punto intermedio para completar nuestro proyecto corroborando transiciones, asi como distintas estrategias de carga de datos.
Para esto hemos creado las páginas restantes con el contenido ofrecido por las API REST de JSONPlaceholder y Rick&Morty.

También se ha creado un componente que muestra un fallback en la carga de los componentes lazy.

[Ver imagen](https://github.com/pmNiko/mfe-shell/blob/pages/images/LoadingPage.png?raw=true)


***

### Hook de peticiones Get

Para comprender el funcionamiento marcaremos algunos puntos importantes.
- El custom hook useGetApi recibe dos parametros:
  - Función asyncrona con una query como parametro opcional.
  - Objeto de dos props opcionales: **manual? = false** - **refetching? = null**
  - El hook infiere la interfaz retornada por el callback que recibe como parametro.
  - Se espera que dicha función retorne **T[] | T**.

***

### Directorio api

- En este tenemos las peticiones a las API REST públicas.
- Estas serán pasadas como parametro al hook useGetApi.
- Se indica en cada caso el tipo de retorno.
- En base a estas se crean los loaders.


***


***


### Screenshots

***

![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/pages/characters.png)


***

![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/pages/locations-episodes.png)


***


![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/pages/post-page.png)


***

![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/pages/comments.png)


***

![.](https://github.com/pmNiko/mfe-shell/blob/pages/images/pages/users-todos.png)











