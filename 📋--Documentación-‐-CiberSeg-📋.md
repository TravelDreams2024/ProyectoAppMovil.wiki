# Plan de Seguridad para la aplicación Travel Dreams.

Este plan de seguridad cumple con la Ley de Protección de Datos Personales N° 25.326 de Argentina, asegurando que la recolección, tratamiento y almacenamiento de datos se realicen conforme a las regulaciones locales.

Además, se alinea con estándares internacionales:

- [x] ISO 22301 para garantizar la continuidad del negocio y la recuperación ante incidentes.
- [x] ISO/IEC 27001 para la gestión de la seguridad de la información.
- [x] ISO/IEC 27017 / ISO/IEC 27018 para la protección de datos en servicios de nube.
- [x] ISO/IEC 27701 para la gestión de la privacidad de la información (PII).

Asimismo, el plan incorpora las mejores prácticas de seguridad mediante la implementación de OAuth2 y OpenID Connect para una autenticación y autorización seguras.

## Integrantes
- Fernández, Claudio Ranses
- Cantarino, Emmanuel
- Cascallares, Facundo
- González, Natalia
- Navarrete, Romina Gabriela
- Oro, Yamil Elias
- Ortiz, Fernando Ariel
- Soto Valenzuela, Juan Gabriel

## 1. Cifrado de Datos

### 1.1 Transacciones Seguras
*Política:* Implementar cifrado de extremo a extremo utilizando TLS/SSL.  
*Vulnerabilidad/Ataque Prevenido:* Protege contra la interceptación y el espionaje de datos durante la transmisión, evitando ataques de Man-in-the-Middle (MitM).  
*Fundamentación:* TLS/SSL asegura que los datos personales y de pago estén encriptados durante la transmisión entre el cliente y el servidor, protegiendo la confidencialidad e integridad de la información.

### 1.2 Almacenamiento Seguro
*Política:* Cifrar datos sensibles como la información de tarjetas de crédito tanto en el dispositivo como en la nube (Firebase).  
*Vulnerabilidad/Ataque Prevenido:* Previene el acceso no autorizado y el robo de datos en caso de que el dispositivo o el almacenamiento en la nube se vea comprometido.  
*Fundamentación:* El cifrado de datos en reposo asegura que la información almacenada esté protegida contra accesos no autorizados, incluso si el almacenamiento se ve comprometido.

## 2. Autenticación y Autorización

### 2.1 Autenticación Multifactor (MFA)
*Política:* Implementar MFA usando códigos SMS, aplicaciones de autenticación o biometría.  
*Vulnerabilidad/Ataque Prevenido:* Mitiga ataques de phishing y robo de credenciales al requerir múltiples factores de autenticación para operaciones sensibles.  
*Fundamentación:* MFA añade una capa adicional de seguridad, dificultando el acceso a usuarios no autorizados incluso si sus credenciales son comprometidas.

### 2.2 Auth0
Política: Implementar Auth0 para la autenticación y autorización de usuarios.  
Vulnerabilidad/Ataque Prevenido: Auth0 ofrece protección contra ataques de phishing, fraude de identidad y permite la integración con múltiples proveedores de identidad.

Fundamentación: Auth0 es una solución integral de gestión de identidades que proporciona autenticación multifactor (MFA), gestión de usuarios, y compatibilidad con estándares de seguridad como OAuth2 y OpenID Connect. Esto simplifica la implementación de seguridad robusta y la gestión de usuarios en comparación con una solución personalizada.

### 2.3 JWT (JSON Web Tokens)
Política: Utilizar JWT para la gestión de sesiones y autorización de usuarios.  
Vulnerabilidad/Ataque Prevenido: JWT ayuda a prevenir el secuestro de sesión y el acceso no autorizado mediante la implementación de tokens firmados y cifrados.  
Fundamentación: JWT es una técnica eficiente para la autenticación y autorización, proporcionando un formato compacto y autónomo para representar claims (afirmaciones) entre partes. Permite la verificación y decodificación del token sin la necesidad de una consulta continua a un servidor de autenticación. Es ideal para aplicaciones con requisitos de rendimiento y escalabilidad.

### 2.4 Control de Acceso
Política: Implementar un sistema de control de acceso para asegurar que los usuarios solo accedan a los recursos y funciones autorizados.  
Vulnerabilidad/Ataque Prevenido: Previene el acceso no autorizado a funcionalidades y datos que no correspondan al rol del usuario.  
Fundamentación: Asegura que los usuarios solo puedan acceder a recursos necesarios para su función, reduciendo el riesgo de exposición de datos sensibles.

## 3. Protección Contra Ingeniería Inversa

### 3.1 Ofuscación de Código
Política: Utilizar técnicas de ofuscación de código para dificultar la ingeniería inversa.  
Vulnerabilidad/Ataque Prevenido: Reduce la capacidad de los atacantes para analizar y manipular el código fuente de la aplicación.  
Fundamentación: La ofuscación complica la comprensión del código para los atacantes, dificultando la identificación de vulnerabilidades y la explotación de la aplicación.

## 4. Monitoreo y Detección de Fraudes

### 4.1 Análisis de Comportamiento
Política: Implementar sistemas que monitoreen patrones de comportamiento sospechosos.  
Vulnerabilidad/Ataque Prevenido: Detecta y previene actividades fraudulentas, como múltiples transacciones fallidas.  
Fundamentación: El análisis de comportamiento ayuda a identificar anomalías y patrones sospechosos que podrían indicar intentos de fraude.

### 4.2 Alertas en Tiempo Real (Notificaciones Push)
Política: Configurar alertas para actividades inusuales.  
Vulnerabilidad/Ataque Prevenido: Permite una respuesta rápida a intentos de fraude o ataques en curso.  
Fundamentación: Las alertas en tiempo real ayudan a los equipos de seguridad a responder de manera proactiva a incidentes de seguridad.

## 5. Gestión Segura de Sesiones

### 5.1 Tokens de Sesión Seguros
Política: Utilizar tokens seguros para la gestión de sesiones, con expiración después de un tiempo determinado.  
Vulnerabilidad/Ataque Prevenido: Previene el secuestro de sesiones y el uso indebido de sesiones activas.  
Fundamentación: Los tokens seguros y con expiración limitan el tiempo durante el cual un token es válido, reduciendo el riesgo de secuestro de sesión.

### 5.2 Protección Contra Secuestro de Sesión
Política: Implementar mecanismos para prevenir el secuestro de sesiones, como cookies seguras y regeneración de tokens.

Vulnerabilidad/Ataque Prevenido: Protege contra el secuestro de sesión y accesos no autorizados.  
Fundamentación: Las cookies seguras y la regeneración de tokens después de operaciones críticas ayudan a prevenir el secuestro de sesión y la exposición de datos sensibles.

## 6. Cumplimiento de la Ley de Protección de Datos

### 6.1 Recolección Mínima de Datos
Política: Recoger solo los datos esenciales y minimizar la retención de datos personales.  
Vulnerabilidad/Ataque Prevenido: Reduce el riesgo asociado con el almacenamiento prolongado de datos personales.  
Fundamentación: Limitar la recolección y retención de datos personales ayuda a cumplir con las regulaciones y a proteger la privacidad de los usuarios.

### 6.2 Consentimiento Informado
Política: Obtener el consentimiento informado de los usuarios para la recolección y uso de sus datos.  
Vulnerabilidad/Ataque Prevenido: Asegura que los usuarios estén al tanto y acepten el uso de sus datos, cumpliendo con regulaciones de protección de datos.  
Fundamentación: El consentimiento informado es un requisito legal y ético que asegura la transparencia en la recolección y uso de datos personales.

### 6.3 Política de Privacidad
Política: Incluir un check box - "Acepto política de privacidad" en la actividad de registro.  
Vulnerabilidad/Ataque Prevenido: Asegura que los usuarios acepten los términos y condiciones, cumpliendo con la normativa de protección de datos.  
Fundamentación: Facilita que los usuarios conozcan y acepten la política de privacidad, mejorando la transparencia y el cumplimiento legal.

## 7. Actualizaciones y Parches

### 7.1 Mantén la Aplicación Actualizada
Política: Liberar actualizaciones y parches de seguridad regularmente.  
Vulnerabilidad/Ataque Prevenido: Corrige vulnerabilidades conocidas y previene exploits basados en fallos de seguridad.  
Fundamentación: Las actualizaciones periódicas ayudan a mantener la aplicación segura contra vulnerabilidades descubiertas y nuevas amenazas.

### 7.2 Notificación de Seguridad
Política: Informar a los usuarios sobre actualizaciones de seguridad importantes.  
Vulnerabilidad/Ataque Prevenido: Asegura que los usuarios mantengan sus aplicaciones actualizadas y protegidas.  
Fundamentación: Mantener a los usuarios informados sobre actualizaciones de seguridad mejora la protección general de la aplicación.

## 8. Pruebas de Seguridad

### 8.1 Pruebas de Penetración
Política: Realizar pruebas de penetración periódicas.  
Vulnerabilidad/Ataque Prevenido: Identifica y corrige vulnerabilidades antes de que puedan ser explotadas por atacantes.  
Fundamentación: Las pruebas de penetración simulan ataques para evaluar la seguridad de la aplicación y detectar vulnerabilidades.

### 8.2 Auditorías de Seguridad
Política: Implementar auditorías regulares de seguridad.  
Vulnerabilidad/Ataque Prevenido: Asegura que todos los controles de seguridad estén funcionando correctamente.  
Fundamentación: Las auditorías de seguridad revisan y verifican la efectividad de las políticas y controles de seguridad implementados.

## 9. Protección Contra Ataques de Inyección

### 9.1 Validación de Entradas del Usuario
Política: Validar todas las entradas del usuario para prevenir inyecciones SQL u otros ataques de inyección.  
Vulnerabilidad/Ataque Prevenido: Evita ataques que podrían manipular o robar datos de la base de datos.  
Fundamentación: La validación adecuada de entradas previene la ejecución de comandos maliciosos dentro de la base de datos.

### 9.2 Control de Integridad de la Aplicación
Política: Implementar verificación de integridad del código y firmar digitalmente la aplicación.  
Vulnerabilidad/Ataque Prevenido: Detecta modificaciones no autorizadas y asegura la integridad del código.  
Fundamentación: La firma digital asegura que la aplicación no ha sido alterada y que proviene de una fuente confiable.

### 9.3 Protección de API
Política: Asegurar que todas las llamadas a APIs estén autenticadas y autorizadas, e implementar rate limiting.  
Vulnerabilidad/Ataque Prevenido: Previene accesos no autorizados y ataques de fuerza bruta.  
Fundamentación: La autenticación y autorización de APIs aseguran que solo los usuarios y servicios válidos puedan interactuar con la aplicación, mientras que el rate limiting mitiga ataques de fuerza bruta.

## 10. Uso de Caracteres Especiales

### 10.1 Contraseñas Fuertes
Política: Requerir el uso de caracteres especiales (e.g., !, @, #, $, %) en contraseñas para mejorar su seguridad.  
Vulnerabilidad/Ataque Prevenido: Aumenta la complejidad de las contraseñas, haciéndolas más difíciles de adivinar.  
Fundamentación: Los caracteres especiales incrementan la dificultad de adivinar contraseñas en ataques automatizados.

### 10.2 Validación de Datos
Política: Validar y sanitizar caracteres especiales en entradas de usuario para prevenir ataques.  
Vulnerabilidad/Ataque Prevenido: Protege contra manipulaciones maliciosas al manejar correctamente los caracteres especiales.  
Fundamentación: La validación y escape adecuado de caracteres especiales previene ataques de inyección y asegura que el procesamiento de datos sea seguro.

### 10.3 Botón de Arrepentimiento
Política: Asegurar la disponibilidad del botón de arrepentimiento en la sección de reservas dentro de la app, garantizando que todas las solicitudes de cancelación estén autenticadas y autorizadas.  
Vulnerabilidad/Ataque Prevenido: Previene el uso no autorizado del botón por parte de terceros o bots, y evita la cancelación masiva de reservas mediante ataques automatizados.  
Fundamentación: La implementación del botón de arrepentimiento con autenticación asegura que solo los usuarios que realizaron la reserva o compra puedan solicitar su cancelación. Esto protege tanto a la empresa como a los consumidores de fraudes o abusos, garantizando un proceso seguro y conforme a la normativa legal vigente en protección al consumidor.

## 11. Protección de Datos Sensibles
### 11.1 Encriptación de Datos Sensibles
**Política:** Implementar encriptación de datos sensibles almacenados en el dispositivo y en la nube.  
**Vulnerabilidad/Ataque Prevenido:** Protege contra el acceso no autorizado y la exposición de datos sensibles.  
**Fundamentación:** La encriptación de datos asegura que la información sensible, como la información de las tarjetas de crédito, esté protegida incluso si el almacenamiento se ve comprometido.

### 11.2 Anonimización de Datos
**Política:** Anonimizar datos personales siempre que sea posible.  
**Vulnerabilidad/Ataque Prevenido:** Reduce el riesgo de exposición de datos personales en caso de una violación de seguridad.  
**Fundamentación:** La anonimización de datos asegura que la información no se pueda rastrear a individuos específicos, protegiendo así la privacidad de los usuarios.

## 12. Protección de la Privacidad del Usuario
### 12.1 Derecho a la Rectificación
**Política:** Permitir que los usuarios accedan y modifiquen su información personal almacenada en la aplicación.  
**Vulnerabilidad/Ataque Prevenido:** Asegura que los datos incorrectos sean corregidos, protegiendo la integridad de la información.  
**Fundamentación:** Permitir a los usuarios corregir su información personal es un derecho fundamental que mejora la confianza en la aplicación y asegura el cumplimiento de las regulaciones de protección de datos.

### 12.2 Derecho a la Eliminación
**Política:** Facilitar el proceso de eliminación de datos personales a solicitud del usuario.  
**Vulnerabilidad/Ataque Prevenido:** Asegura que los datos personales sean eliminados de manera adecuada, reduciendo el riesgo de exposición no autorizada.  
**Fundamentación:** Cumplir con el derecho de los usuarios a eliminar sus datos es esencial para garantizar la privacidad y la confianza en el manejo de información sensible.

## 13. Respuesta a Incidentes de Seguridad
### 13.1 Plan de Respuesta a Incidentes
**Política:** Establecer un plan de respuesta a incidentes que detalle los pasos a seguir en caso de una violación de seguridad.  
**Vulnerabilidad/Ataque Prevenido:** Permite una respuesta rápida y eficaz, minimizando el impacto de la violación.  
**Fundamentación:** Un plan bien definido asegura que el equipo de seguridad esté preparado para manejar incidentes de manera eficiente y cumpliendo con las normativas de notificación.

### 13.2 Notificación a Usuarios
**Política:** Notificar a los usuarios en caso de una violación de datos que afecte su información personal.  
**Vulnerabilidad/Ataque Prevenido:** Aumenta la transparencia y permite a los usuarios tomar medidas protectoras.  
**Fundamentación:** La notificación rápida a los usuarios es esencial para mantener la confianza y permite a los afectados tomar acciones para proteger su información.




