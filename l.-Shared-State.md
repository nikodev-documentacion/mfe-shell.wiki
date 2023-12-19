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


<br>

> [!IMPORTANT]
>
> **Conclusiones preliminares**
>
> - Con este enfoque logramos tener una separación de responsabilidades.
> - La carga de las páginas será bajo demanda, por lo que habrá una mejora en la UX.
> - La protección de rutas es granular, se podría haber optado por definir un PublicLayout y un PrivateLayout.
> - Los loaders mejoran la legibilidad del enrutador y permiten la precarga de datos(Se ejecuta en el cliente).


<br>

> [!CAUTION]
>
> **Conclusiones finales**
>
> - El root path del App Shell se utiliza como punto de referencia de los subenrutadores.
> - El root path del App Shell es pasado como prop de los parcel para ser concatenados.
> - Se usa el comodin **`*`** este ayuda en el reload de la app para no perder referencia.
> - Se debe tener especial cuidado al utilizar hojas de estilo css.
> - Al consumir un store es buena idea generar una capa de abstracción para desacoplar el servicio.
> - No es obligatorio pero sería recomendable si estamos trabajando con TS interfacear el servicio remoto, 
>   tal como lo hacemos cuando consumimos una API REST.
> - Declaraciones de librerías compartidas en el archivo de configuración de vite.
> - Tener en cuanta el contexto a la hora de programar un redireccionamiento.
 
---

<p align="center">
    Sreenshots
</p>

<p align="center">
    <img alt="Shell" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell.png" width="45%" />
    <img alt="Register" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell-register.png" width="45%" />
</p>

<p align="center">
    <img alt="Login" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell-login.png" width="45%" />
    <img alt="Profile" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell-profile.png" width="45%" />  
</p>

<p align="center">
    <img alt="Authorize" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell-authorize.png" width="45%" />
    <img alt="Gallery" src="https://github.com/pmNiko/mfe-shell/blob/shared-state/images/final/mf-shell-gallery.png" width="45%" />
</p>


