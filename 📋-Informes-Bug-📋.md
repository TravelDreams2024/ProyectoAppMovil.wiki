![banner](https://github.com/ccrrff2014/PruebasTravel/blob/8bf83e539b2d4d9bd06f2740e679fc9a92c0b2d9/NO%20BORRAR/Wiki%20Barra01b.png)


###  Informe de resolucion de bug 001

---

**ID del Error**: BUG-TC006-001  
**Título**: La aplicación permite la creación de cuentas con información no válida  
**Estado**: Cerrado  
**Fecha de Resolución**: 28/10/2024  
**Solucionado por**: TravelDreams

**Descripción del Problema**:  

La plataforma permitía a los usuarios registrarse con información inválida, como nombres y apellidos que contenían números, números de identificación con longitud incorrecta y correos electrónicos mal formateados. Esta falta de validación afectaba la calidad de los datos almacenados en el sistema y generaba una mala experiencia de usuario, pues no se advertía al usuario sobre los errores en los datos ingresados.

**Causa Raíz**:  

Durante la fase inicial de desarrollo del formulario de registro, no se aplicaron controles específicos en los campos de nombre, apellido, DNI y correo electrónico. Esto permitía que información incorrecta pasara y se almacenara en el sistema sin restricciones.

**Acciones Implementadas**:  

1. **Validaciones en el Formulario de Registro**:

   - Se incorporó una restricción para evitar caracteres numéricos en los campos de nombre y apellido.
   - Se añadió una verificación de longitud en el campo de DNI para que cumpla con los requisitos de formato.
   - Se implementaron verificaciones de formato en el campo de correo electrónico, asegurando su validez como dirección de email.

2. **Mensajes de Error Específicos**:  

   - Se crearon mensajes de error claros y descriptivos que notifican al usuario sobre la entrada de datos incorrectos en cada campo específico. La interfaz de usuario ahora muestra estos mensajes en tiempo real, permitiendo correcciones inmediatas.

3. **Pruebas de Validación Manuales**:  

   - Se llevaron a cabo pruebas detalladas para confirmar que no es posible el registro con datos inválidos en ningún campo. También se verificó que cada tipo de error muestra el mensaje adecuado.

4. **Lanzamiento de Actualización**:  

   - Se desplegó una nueva versión de la aplicación que incorpora todas estas validaciones en el formulario de registro.

**Resultados de las Pruebas**:  

- **Caso Aprobado**: El registro se realiza correctamente cuando el usuario ingresa información válida en todos los campos. Cualquier intento de registro con datos inválidos es rechazado.
  
- **Caso Fallido**: Si se introducen números en los campos de nombre o apellido, aparece el mensaje: "El nombre y apellido no pueden incluir números." Si el DNI tiene una longitud incorrecta, el mensaje mostrado es: "El DNI debe tener la longitud adecuada." Si el correo electrónico no sigue el formato válido, se muestra: "El formato del correo electrónico es incorrecto.


**Imagen  ilustrativa**

[url=https://postimg.cc/Btv6SMd2][img]https://i.postimg.cc/Btv6SMd2/Registro-Exitoso-falso.png[/img][/url] [url=https://postimg.cc/V51CwqR8][img]https://i.postimg.cc/V51CwqR8/Apellido-Letras-Acentos-Apostrofes.png[/img][/url] [url=https://postimg.cc/kDctg21t][img]https://i.postimg.cc/kDctg21t/Apellido-Minimo-3-Letras.png[/img][/url] [url=https://postimg.cc/fJRStMpq][img]https://i.postimg.cc/fJRStMpq/Check-Box-Politica-de-Privacidad.png[/img][/url]

[url=https://postimg.cc/ykpg0wz1][img]https://i.postimg.cc/ykpg0wz1/Confirmar-Contrase-a-Las-contrase-as-deben-ser-iguales.png[/img][/url] [url=https://postimg.cc/w1tt206h][img]https://i.postimg.cc/w1tt206h/Contrase-a-Minimo-1-caracter-especial.png[/img][/url] [url=https://postimg.cc/HrfrhXxF][img]https://i.postimg.cc/HrfrhXxF/Contrase-a-Minimo-1-Mayuscula-Obligatoria.png[/img][/url] [url=https://postimg.cc/KKB1Sj3j][img]https://i.postimg.cc/KKB1Sj3j/Contrase-a-Usuario-Correcto.png[/img][/url]

[url=https://postimg.cc/qhrzkr2L][img]https://i.postimg.cc/qhrzkr2L/Contrase-a-Usuario-puede-revelar-contrase-a.png[/img][/url] [url=https://postimg.cc/gXKrj7DP][img]https://i.postimg.cc/gXKrj7DP/Correo-Usuario-ya-registrado.png[/img][/url] [url=https://postimg.cc/QKxCTq4K][img]https://i.postimg.cc/QKxCTq4K/Nombre-Letras-Acentos-Apostrofes.png[/img][/url] [url=https://postimg.cc/BtqXkqSZ][img]https://i.postimg.cc/BtqXkqSZ/Nombre-Minimo-3-Letras.png[/img][/url]

[url=https://postimg.cc/s1wvRtxY][img]https://i.postimg.cc/s1wvRtxY/Nombre-y-Apellido-No-pueden-ser-iguales.png[/img][/url] [url=https://postimg.cc/hfvh4pQH][img]https://i.postimg.cc/hfvh4pQH/Registro-No-se-permiten-campos-vacios.png[/img][/url] [url=https://postimg.cc/F76zY3j1][img]https://i.postimg.cc/F76zY3j1/Registro-Un-mensaje-Indica-Registro-Exitoso-y-Direcciona-a-activity-Login.png[/img][/url] 