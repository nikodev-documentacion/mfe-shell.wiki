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





