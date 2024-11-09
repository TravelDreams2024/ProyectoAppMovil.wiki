## Reformulacion de plan de seguridad aplicado al proyecto Travel Dreams

Análisis detallado de la interrelación entre ciberseguridad y testing, con el objetivo de asegurar que las prácticas de testing estén alineadas con las políticas de seguridad establecidas para la aplicación TravelDreams. Se planificó al menos un caso de prueba por cada integrante del equipo, basado en las políticas de seguridad relevantes. Cada caso de prueba fue diseñado utilizando la plantilla de test case propuesta, garantizando que se abordaran aspectos críticos de la seguridad en cada fase del desarrollo.

Además, se asignó una frecuencia de ejecución y responsables para cada prueba, permitiendo un enfoque sistemático en la validación de la seguridad de la aplicación. Esta integración de ciberseguridad en el proceso de testing no solo refuerza la robustez de la aplicación, sino que también contribuye a la creación de un entorno más seguro para los usuarios finales, cumpliendo con las normativas y mejores prácticas del sector.



## 1. Transacciones Seguras (1.1)
- **Política:** Implementar cifrado de extremo a extremo utilizando TLS/SSL.
- **Prevención:** Protege contra la interceptación y el espionaje de datos durante la transmisión.
- **Fundamentación:** Asegura la confidencialidad e integridad de la información.

## 2. JWT (JSON Web Tokens) (2.3)
- **Política:** Utilizar JWT para la gestión de sesiones y autorización de usuarios.
- **Prevención:** Previene el secuestro de sesión y el acceso no autorizado.
- **Fundamentación:** Proporciona un formato compacto y autónomo para la autenticación y autorización.

## 3. Recolección Mínima de Datos (6.1)
- **Política:** Recoger solo los datos esenciales y minimizar la retención de datos personales.
- **Prevención:** Reduce el riesgo asociado con el almacenamiento prolongado de datos.
- **Fundamentación:** Ayuda a cumplir con regulaciones y proteger la privacidad.

## 4. Consentimiento Informado (6.2)
- **Política:** Obtener el consentimiento informado de los usuarios para la recolección y uso de sus datos.
- **Prevención:** Asegura que los usuarios estén al tanto y acepten el uso de sus datos.
- **Fundamentación:** Requisito legal y ético que asegura la transparencia.

## 5. Política de Privacidad (6.3)
- **Política:** Incluir un checkbox para aceptar la política de privacidad en la actividad de registro.
- **Prevención:** Asegura que los usuarios acepten los términos y condiciones.
- **Fundamentación:** Facilita que los usuarios conozcan y acepten la política de privacidad.

## 6. Contraseñas Fuertes (10.1)
- **Política:** Requerir el uso de caracteres especiales en contraseñas.
- **Prevención:** Aumenta la complejidad, dificultando la adivinanza.
- **Fundamentación:** Mejora la seguridad frente a ataques automatizados.

## 7. Validación de Entradas del Usuario (9.1)
- **Política:** Validar todas las entradas del usuario para prevenir inyecciones SQL.
- **Prevención:** Evita ataques que podrían manipular o robar datos de la base de datos.
- **Fundamentación:** Previene la ejecución de comandos maliciosos.

## 8. Validación de Datos (10.2)
- **Política:** Validar y sanitizar caracteres especiales en entradas de usuario.
- **Prevención:** Protege contra manipulaciones maliciosas.
- **Fundamentación:** Previene ataques de inyección y asegura el procesamiento seguro.

## 9. Botón de Arrepentimiento (10.3)
- **Política:** Asegurar la disponibilidad del botón de arrepentimiento en la sección de reservas.
- **Prevención:** Previene el uso no autorizado del botón y cancelaciones masivas.
- **Fundamentación:** Asegura que solo los usuarios autorizados puedan cancelar reservas, protegiendo contra fraudes.

Video De Ciberseguridad 
 
https://drive.google.com/file/d/1UgAcsb5jyhc74nFQb6bNbysQPAxfK59W/view?usp=sharing

## Interelacion entre Historias de Usuario y Políticas de Seguridad en el Proyecto

Este documento muestra la conexión entre las historias de usuario del proyecto y las políticas de seguridad que es necesario aplicar. También se abordan las políticas de seguridad que aunque no sean requeridas de forma explícita por los usuarios, deben ser incorporadas como parte de las buenas prácticas en ciberseguridad.

#US01 - Bienvenida
Rol: Usuario.

Características: La página de bienvenida de TravelDreams debe ser visualmente atractiva y ofrecer acceso directo a las funcionalidades principales, como explorar destinos y ver el carrito de compras. Además, debe incluir un botón visible para "Registrarse" o "Iniciar Sesión", ya que el registro es necesario para acceder a las funciones personalizadas y protegidas de la aplicación.

#US07 - Ciberseguridad y Plan de Seguridad
Rol: Administrador.
Características: Desarrollar un plan de seguridad que contemple las políticas y procedimientos necesarios para proteger la aplicación.
Requerimientos de Seguridad: Implementar medidas de seguridad adecuadas para proteger los datos sensibles de los usuarios y la infraestructura de la aplicación.

#US10 - Seguridad en el pago
Rol: Usuario.
Características: Garantizar que el proceso de pago sea seguro y que la información financiera del usuario esté protegida.
Requerimientos de Seguridad: Implementar cifrado y validación en las transacciones para prevenir fraudes y accesos no autorizados.

#US16 - Implementación de Seguridad JWT
Rol: Usuario.
Características: Utilizar JSON Web Tokens (JWT) para la autenticación y autorización del usuario.
Requerimientos de Seguridad: Asegurar que los tokens sean generados y verificados correctamente para evitar accesos no autorizados a las funcionalidades protegidas de la aplicación.


