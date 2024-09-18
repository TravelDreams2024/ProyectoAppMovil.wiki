# Plan de Seguridad para la aplicación Travel Dreams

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
*Política:* Implementar Auth0 para la autenticación y autorización de usuarios.  
*Vulnerabilidad/Ataque Prevenido:* Auth0 ofrece protección contra ataques de phishing, fraude de identidad y permite la integración con múltiples proveedores de identidad. 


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
*Política:* Implementar Auth0 para la autenticación y autorización de usuarios.  
*Vulnerabilidad/Ataque Prevenido:* Auth0 ofrece protección contra ataques de phishing, fraude de identidad y permite la integración con múltiples proveedores de identidad.  





