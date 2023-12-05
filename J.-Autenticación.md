### Protección de rutas 

[Rama enlazada](https://github.com/pmNiko/mfe-shell/tree/fb-auth)

***

Para proteger las rutas de la app se pueden implementar distintas estrategias, 
en este caso creamos un HOC-component que se encarga de ejecutar la comprobación de autorización 
antes de renderear el componente que envuelve.

***

### Firebase

Para no tener que desarrollar un back-end desde cero, implementación de JWT, etc...
Utilizaremos el SDK de firebase que ya nos ofrece una menera agil para el manejo de sesión de usuarios. 
De esta manera nos enfocaremos en la lógica de autorización de rutas a travéz de los metos de:
 - createUserWithEmailAndPassword
 - signInWithEmailAndPassword
 - signWithGoogle
 - signOut
 - onAuthStateChanged

### Store Global

1. Hemos creado un store global par ael manejo de sesión de usuario a travéz de **zustand**.
Dicho store manejará un objeto con un valor booleano para saber si el usuario esta logueado 
y un objeto userData para contener los valores devueltos por provider al iniciar sesión. Estos 
datos será reflejado en el componente **Profile**.   
2. Además se ha creado un custom hook para suscribirse a los cambios de sesión de usuario. 

### Ruta protegida

- La ruta protegida _isProtectedModule_ se ha envuelto en el componente Protected el cual corrobora si existe 
una sesión de usuario iniciada, de lo contrario redirige al index.

***

### Screenshots

![.](https://github.com/pmNiko/mfe-shell/blob/fb-auth/images/auth/auth.png)

![.](https://github.com/pmNiko/mfe-shell/blob/fb-auth/images/auth/logged.png)

![.](https://github.com/pmNiko/mfe-shell/blob/fb-auth/images/auth/gallery.png)




