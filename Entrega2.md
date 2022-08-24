# Entrega 2

## Registro, login y administración de usuarios

**URL Web Heroku**: [https://lavaderos-online.herokuapp.com/](https://lavaderos-online.herokuapp.com/)

**URL Solo para usuarios logueados**

_URL:_ [https://lavaderos-online.herokuapp.com/perfil/](https://lavaderos-online.herokuapp.com/perfil/)

### Flujo de Estados Usuario

![image](https://user-images.githubusercontent.com/88361208/186300270-6d3cd49e-2fc1-4846-b81a-9e7ca7fbfa5b.png)

### Aclaraciones diagrama de estados
* **No registrado:** El usuario podrá ver la página principal, pero no podrá acceder a funcionalidades como creación de perfil
* **Parcialmente activo:** El usuario se encuentra parcialmente activo, pendiente de validar su cuenta mediante el correo, por lo que tendrá acceso a solo un grupo de funciones
* **Activo:** El usuario se encuentra activo por completo por lo que podrá acceder a la totalidad de funciones
* **Eliminado:** La cuenta de usuario ha sido eliminada por el administrador por algún incumplimiento del usuario. También puede ser dada de baja por el usuario

### Flujo de páginas de Usuario

![image](https://user-images.githubusercontent.com/88361208/186300514-eab3fb41-8bf5-4949-af57-995e4cd638c8.png)

### Aclaraciones sobre el diagrama de páginas
El usuario ingresa a la página y cuando quiere acceder a la misma presiona el botón “Ingresar”, para acceder al formulario de inicio de sesión, donde coloca sus credenciales y hace clic en “Iniciar sesión” para ingresar. Luego de esto, será llevado nuevamente a la página de inicio. En caso de que el usuario no posea una cuenta, podrá crearla presionando el botón “Registrar” para acceder al formulario de registro.

