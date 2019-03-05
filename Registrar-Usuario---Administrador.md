- ## **REGISTRAR USUARIO \- ADMINISTRADOR**
   * Este proceso corresponde al rol administrador(es) para concebir la información de algún usuario.
- ### **CAMPOS**
   * **Nombre** -> Ingresar sus dos nombres (si los tiene).
   * **Apellido** -> Ingresar sus dos apellidos (si los tiene).
   * **Cédula** -> Ingresar el número de documento de identidad.
   * **Celular** -> Ingresar el número de teléfono del usuario a registrar.
   * **Email** -> Ingresar el email del usuario.
   * **Password** -> Ingresar la contraseña del usuario.
   * **Rol** -> Ingresar el rol que tiene dentro de la entidad. -> Administrador, cajero, Asesor
- ### **VALIDACIONES**
   * Sacando el código postal el numero de teléfono debe tener máximo 10 dígitos.
   * El email de ser existente, activo, deber tener el arroba ***@*** y final debe tener un ***.com*** ó ***.es***.
   * La contraseña debe ser alfanumérico de al menos 8 caracteres.
   * Se selecciona el rol que ejerce el usuario en la entidad, ya sea asesor o cajero.
- ### **ERRORES**
   * Si al  ingresar el número de teléfono se pasa el tope de dígitos ya mencionados; se le avisa al administrador por medio de una ventana el problema de no cumplir con el tope.
   * Si al guardar el email no tiene el arroba o no termina en *.com* o *.es*;se le avisa al administrador por medio de una ventana el error de no tener en cuenta lo ya establecido.
   *El Rol debe ser asesor o cajero.
- ### **RESULTADOS**
   * El usuario registrado por el administrador  es creado satisfactoriamente.