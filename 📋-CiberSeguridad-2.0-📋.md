![banner](https://github.com/ccrrff2014/PruebasTravel/blob/8bf83e539b2d4d9bd06f2740e679fc9a92c0b2d9/NO%20BORRAR/Wiki%20Barra01b.png)

##  Reformulacion de Plan de Seguridad - Proyecto Travel Dreams

###  Objetivo
Este documento tiene como propósito establecer las políticas de seguridad y las prácticas de protección aplicadas en el proyecto **TravelDreams.** Estas políticas están diseñadas para cumplir con los tres pilares fundamentales de la ciberseguridad:
- **Confidencialidad**: asegurando que la información de los usuarios esté protegida contra accesos no autorizados.
- **Integridad**: manteniendo la precisión y consistencia de los datos.
- **Disponibilidad**: garantizando que los servicios estén accesibles para los usuarios cuando los necesiten.

Las políticas establecidas en este documento están alineadas con estándares internacionales, como las normas **ISO/IEC 27001** para la gestión de la seguridad de la información, y se ajustan a las mejores prácticas del sector para asegurar una protección continua frente a amenazas y preservar la integridad de los servicios.

Las políticas implementadas en este plan de seguridad serán monitoreadas y auditadas de manera continua, con una revisión formal cada seis meses o inmediatamente después de cualquier incidente de seguridad. En caso de identificar vulnerabilidades o cambios significativos en los sistemas, las medidas de seguridad se actualizarán para asegurar el cumplimiento de las normativas vigentes y las mejores prácticas del sector.

### Procedimientos de Validación y Verificación
Las pruebas de validación y verificación de las medidas de seguridad se llevarán a cabo en un plazo máximo de 30 días después de cada ciclo de revisión semestral. Estas pruebas incluirán:
- Análisis de vulnerabilidades.
- Pruebas de penetración.
- Auditorías de configuración.

El **Equipo de Seguridad de TravelDreams** será el responsable de ejecutar estas pruebas, evaluando, mitigando y reportando los riesgos identificados para asegurar la continuidad y protección de los servicios.

## Políticas de Seguridad

### 1. Seguridad de Registro de Usuarios con Aceptación de Políticas de Privacidad
- **Política**: **TravelDreams** garantiza que los usuarios comprendan y acepten las políticas de privacidad antes de acceder a las funcionalidades personalizadas de la aplicación.
- **Objetivo**: Proteger la privacidad de los usuarios y minimizar el riesgo de malentendidos al asegurar que comprendan y acepten las políticas de privacidad desde el momento de su registro.
- **Proceso de Aceptación**: 
    - El registro solo será posible después de que el usuario marque un checkbox de aceptación de las políticas de privacidad.
    - La política de privacidad se presentará en una pantalla estática donde el usuario podrá leer el contenido completo.
- **Control de Registro**: El botón "Registrarse" permanecerá deshabilitado hasta que el checkbox de aceptación esté marcado.
- **Verificación de Consentimiento**: Al presionar "Registrarse", la aplicación validará que el checkbox esté marcado.
- **Conclusión**: El estado de aceptación de las políticas de privacidad será registrado en los logs internos del sistema.
![CheckBox - Politica de Privacidad](https://github.com/user-attachments/assets/dd3163c6-16dd-4574-bedf-fa8a11aa3223)![Sin título](https://github.com/user-attachments/assets/89414f0e-43d2-43eb-bd24-652fa6d5f485)

### 2. Protección de Datos y Aislamiento en TravelDreams
- **Política**: Implementación de medidas de seguridad basadas en las características integradas de **Android** para garantizar la protección de los datos del usuario y la integridad del sistema.
- **Objetivo**: Asegurar que la aplicación **TravelDreams** se ejecute en un entorno seguro, protegiendo los datos del usuario.
- **Condiciones**:
  - **Aislamiento de Aplicaciones**: Android ejecuta cada aplicación en un entorno aislado.
  - **Tecnologías de Mitigación de Riesgos**: Uso de ASLR y NX para proteger la memoria del sistema.
  - **Permisos del Sistema**: Android solicita permisos explícitos del usuario antes de acceder a funciones sensibles.
- **Conclusión**: Estas medidas aseguran un entorno seguro y confiable para los usuarios.
![docoficial](https://github.com/user-attachments/assets/ad055461-8940-4d11-9ec2-e229eceb9ddc)


### 3. Protección contra Ataques de Fuerza Bruta y Seguridad de Credenciales
- **Política**: Medidas para proteger las cuentas de usuario contra ataques de fuerza bruta, incluyendo contraseñas fuertes, bloqueo tras intentos fallidos y autenticación JWT con expiración.
- **Objetivo**: Proteger las credenciales y seguridad de las cuentas de usuario.
- **Condición**:
    - Las contraseñas deben cumplir con requisitos de complejidad.
    - Limitación en intentos fallidos.
    - Tokens JWT con tiempo de expiración.
- **Conclusión**: Estas medidas minimizan el riesgo de ataques de fuerza bruta.
![Contraseña - Minimo 1 caracter especial](https://github.com/user-attachments/assets/19bd8cd4-7234-4833-bb9a-3de93387096a)![Contraseña - Minimo 1 Mayuscula Obligatoria](https://github.com/user-attachments/assets/ad6f8a88-45c9-4e25-bd91-c09940f2e0f3)

### 4. Seguridad contra Ataques Cross-Site Scripting (XSS)

- **Objetivo**: Prevenir ataques XSS y proteger datos sensibles.
- **Condición de Seguridad**:
  - **Backend**: Los datos ingresados son sanitizados y validados.
  - **Frontend**: Validación y sanitización de datos antes de ser enviados al backend.
  - **Manejo de Errores**: Mensajes de error controlados para evitar revelación de información técnica.
- **Conclusión**: Estas prácticas minimizan significativamente el riesgo de ataques XSS.

### 5. Prevención de Secuestro de Sesión
- **Objetivo**: Prevenir el acceso no autorizado a las cuentas de usuario mediante autenticación segura.
- **Condiciones**:
  - **Tokens JWT con Expiración Rápida**: 30 minutos para tokens de acceso y 7 días para tokens de refresco.
  - **Blacklist de Tokens**: Invalida tokens de refresco tras su uso.
- **Conclusión**: La seguridad de las sesiones de usuario se refuerza, minimizando el riesgo de secuestro de sesión.

### 6. Autenticación y Autorización
- **Objetivo**: Asegurar la autenticación y control de acceso mediante autorización basada en roles.
- **Condiciones**:
  - **Autenticación JWT**: Proceso de autenticación de sesiones seguras.
  - **Autorización Basada en Roles**: Controla el acceso a funciones sensibles según el rol del usuario.
- **Conclusión**: Este sistema garantiza el acceso seguro a los recursos de la aplicación.

![Correo - Usuario ya registrado](https://github.com/user-attachments/assets/83f8a428-a27d-428e-aa23-5d818d28ad55)![Registro - Un mensaje Indica Registro Exitoso y Direcciona a activity Login](https://github.com/user-attachments/assets/62019e47-dd55-4096-bf36-6bb3630b58c9)

### 7. Respaldo de Datos (Backup)
- **Objetivo**: Asegurar la disponibilidad, integridad y recuperación de datos críticos mediante una estrategia de respaldo programada.
- **Directrices**:
  - **Frecuencia de Respaldo**: Respaldo completo semanal y respaldos incrementales diarios.
  - **Almacenamiento Seguro**: Respaldo almacenado en ubicaciones seguras.
- **Conclusión**: La política de respaldo garantiza la continuidad del servicio y la protección de datos en caso de incidentes.
![Apellido - Letras Acentos Apostrofes](https://github.com/user-attachments/assets/96f1c83f-db27-4031-9c45-a66caa529fbc)![Apellido - Minimo 3 Letras](https://github.com/user-attachments/assets/1579bfba-cb9b-4ae4-8d0d-33d54ec105ae)![Registro - No se permiten campos vacios](https://github.com/user-attachments/assets/33eda4b4-8beb-43d6-b717-429cb370994b)![Apellido - Minimo 3 Letras](https://github.com/user-attachments/assets/d25eadc4-8194-48d7-be56-15d29dbd0521)![Nombre y Apellido - No pueden ser iguales](https://github.com/user-attachments/assets/622298e1-204a-4b7a-85d7-f42c9cbffc87)
![Confirmar Contraseña - Las contraseñas deben ser iguales](https://github.com/user-attachments/assets/d71d854f-22df-4d59-a9bb-af0aef46a28d)

---
**Equipo de Seguridad de TravelDreams**

Video De Ciberseguridad

https://drive.google.com/file/d/1UgAcsb5jyhc74nFQb6bNbysQPAxfK59W/view?usp=sharing

Planilla de Test Case InteRelacionado a Testing/Ciberseguridad

https://docs.google.com/spreadsheets/d/18tT1w5peuAM6S60CgGOjVLsK8ywpWD9y/edit?usp=sharing&ouid=101068213612762199208&rtpof=true&sd=true




