### Inicio

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/shared-state)

[mf-auth /main](https://github.com/pmNiko/mf-auth/tree/main)

---

<br>

> [!CAUTION]
>
> **Tener en cuenta**
>
> - Ya hemos definido las bases en el paso anterior, por lo que no debemos preocuparnos por la declaración de módulos.
> - Es importante manejar la mismas versiones de librería en ambos proyectos.
> - Debemos instalar zustand y declarar que será una librería compartida.
> - En este punto ya se limpio todo lo relacionado a Firebase, páginas y componentes.


<br>

> [!NOTE]
>
> **Implementación**
>
> - En los external hemos importado la store.
> - Creamos la interface AuthStore para tener inferencia de tipos.
> - Hacemos uso de la store en ProtectedRoute accediendo a la propiedad **isLogged**
> - En el NavBar haremos uso de la store y de los componentes Profile y Login adosando un link **Registrarse** que redirige 
>   al enrutador anidado en su ruta de **Alta de usuario** dejando expuesta la flexibilidad que nos brinda este enfoque.
> - Se accedera al **MF auth** desde el link de **Registrarse** o si se intenta acceder a la ruta protegida **gallery**.











