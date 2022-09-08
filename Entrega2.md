# Entrega 2

## Registro, login y administración de usuarios

**URL Web Heroku**: [https://lavaderos-online.herokuapp.com/](https://lavaderos-online.herokuapp.com/)

**URL Solo para usuarios logueados**

_URL:_ [https://lavaderos-online.herokuapp.com/perfil/](https://lavaderos-online.herokuapp.com/perfil/)

### Flujo de Estados Usuario

![image](https://user-images.githubusercontent.com/88361208/189184814-5a6b6c8f-7b13-42f2-a6d8-d862936b3f7d.png)

### Aclaraciones diagrama de estados
* **Parcialmente activo:** El usuario se encuentra parcialmente activo, pendiente de validar su cuenta mediante el correo.
* **Activo:** El usuario se encuentra activo por completo por lo que podrá acceder a la totalidad de funciones
* **Eliminado:** La cuenta de usuario ha sido eliminada por el administrador.

### Flujo de páginas de Usuario

![image](https://user-images.githubusercontent.com/88361208/189185399-81747714-59e6-4858-b41e-c6dd4cf1ffdc.png)

### Aclaraciones sobre el diagrama de páginas
El usuario ingresa a la página y cuando quiere acceder a la misma presiona el botón “Ingresar”, para acceder al formulario de inicio de sesión, donde coloca sus credenciales y hace clic en “Iniciar sesión” para ingresar. Luego de esto, será llevado nuevamente a la página de inicio. En caso de que el usuario no posea una cuenta, podrá crearla presionando el botón “Registrar” para acceder al formulario de registro. Al registrarse debe validar el mail para poder activar su cuenta.

### Aclaración respecto a baneos/suspensiones de usuarios
Decidimos que no se aplicarán baneos a **usuarios** ya que estos no realizarán acciones que se puedan clasificar como inapropiadas para el sitio. Por otra parte, sí se puede setear como inactivo a un **lavadero** si este no realiza ningún tipo de operación en el sitio durante un plazo de tiempo.