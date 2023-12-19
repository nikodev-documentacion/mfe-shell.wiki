### Inicio

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/nested-route)

Para poder comprender mejor la estrategia de enrutadores anidados revisar el repositorio 
[App MF-Nested-Router](https://github.com/pmNiko/mf-nested-router-jsonplaceholder-rickandmorty)

***

> [!NOTE]
>
> **Refactor**
>
> - Se refactorizaron las rutas.
> - Creamos un boton de redireccionamiento al Inicio o Home de la App.


***

Por ahora solo hemos diseñado la primera etapa, consumo y uso del micro front en nuestro App Shell.
Para lograr que todo tenga sentido debemos conectarlos mediante un stado compartido.
De esta manera el escenario será el siguiente:
- Estado de sesión de ususario
- Acción para login 
- Acción para logout

Todo esto se logrará a travéz de la creación de un estado compartido creado con zustand.



