- ## **GESTIÓN DE LA INFORMACIÓN DEL USUARIO**
   * Este proceso se trata de la edición de la información ya existente en la base de datos.
   * Esto lo puede hacer tanto el administrador como el usuario respetando ciertos aspectos.
- ### **CAMPOS**
   * **Celular** -> Ingresar el número de teléfono para reemplazar por el guardado en la base de datos.
   * **Email** -> Ingresar el email para reemplazar por el guardado en la base de datos.
   * **Password** -> Ingresar la contraseña del usuario para reemplazar por el guardado en la base de datos.
   * **Estado** -> El administrador asigna un estado al cliente dependiendo de su vinculación con la entidad; ya sea ***activo*** ó ***inactivo***.
- ### **VALIDACIONES**
   * Sacando el código postal el numero de teléfono debe tener máximo 10 dígitos.
   * El email de ser existente, activo, deber tener el arroba ***@*** y final debe tener un ***.com*** ó ***.es***.
   * La contraseña debe ser alfanumérico de al menos 8 caracteres.
   * Se selecciona el rol que ejerce el usuario en la entidad **solo lo puede hacer el administrador**
   * El dueño de la cuenta **solo puede editar el teléfono celular,email y contraseña**.
- ### **ERRORES**
   * Si al  ingresar el número de teléfono se pasa el tope de dígitos ya mencionados; se le avisa al usuario por medio de una ventana el problema de no cumplir con el tope.
   * Si modificar el correo no tiene el arroba o no termina en *.com* o *.es*;se le avisa al usuario por medio de una ventana el error de no tener en cuenta lo ya establecido.
   * El administrador modifica el Rol de asesor o cajero.
- ### **RESULTADOS**
   * El usuario o el administrado han editado la información de forma satisfactoria.