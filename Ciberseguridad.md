### Políticas de Seguridad y Gestión de Accesos


1) Contenerización y Aislamiento de Servicios:
Uso de Docker para aislar los componentes del backend de la aplicación, desarrollado en Django, en contenedores individuales. Esto limita el impacto de vulnerabilidades en los servicios y mejora la seguridad del sistema. Configuraciones de red y permisos específicos se aplican a cada contenedor para un mayor control sobre los accesos y el tráfico interno. Los contenedores están conectados en una red LAN interna, con puertos expuestos a la red externa solo para el proxy en los puertos 80 y 443.
2) Proxy Inverso Seguro con Nginx:
Implementación de Nginx como proxy inverso para recibir todas las solicitudes y redirigirlas hacia los servicios internos. Este sistema oculta la arquitectura interna, dificulta el acceso no autorizado y mitiga ataques como DDoS. Se utiliza un certificado SSL en Nginx para asegurar la confidencialidad e integridad de los datos entre el cliente y el servidor.
3) Autenticación y Autorización con JWT y Auth0:
Uso de JSON Web Tokens (JWT) para la autenticación de usuarios; estos tokens se emiten al inicio de sesión y se envían en cada solicitud. La autenticación mediante JWT mejora la seguridad al tener vigencia limitada y permitir autenticación sin almacenar sesiones en el servidor. Auth0 gestiona la autenticación segura, integrando OAuth y facilitando la autorización para que solo usuarios autorizados accedan a recursos específicos.
4) hCaptcha y Bloqueo de Sesión:
Implementación de hCaptcha para proteger formularios contra bots y automatizaciones maliciosas, añadiendo una barrera de seguridad adicional. Además, se aplica un bloqueo de sesión que restringe los intentos de inicio de sesión fallidos, con un bloqueo temporal de cuenta tras múltiples intentos incorrectos, previniendo ataques de fuerza bruta.
5) Cierre de Sesión Automático por Inactividad
Cierre automático de sesión cuando un usuario permanece inactivo durante un tiempo determinado, protegiendo la privacidad y previniendo el acceso no autorizado en dispositivos desatendidos.
6) Validaciones de Entrada en Formularios:
Validaciones exhaustivas en todos los campos de formularios, incluyendo verificación de formato de correo electrónico y longitud mínima. Esto garantiza la recepción de datos correctos, reduce el riesgo de errores y protege la aplicación contra entradas no válidas.
7) Protección contra Inyección SQL y Enlaces Maliciosos:
Validaciones de entradas para mitigar el riesgo de inyección SQL y asegurar consultas SQL seguras, evitando el acceso no autorizado a datos. Además, se previene la inclusión de URLs en campos no permitidos, reduciendo el riesgo de enlaces maliciosos.
8) Respaldo de Base de Datos:
Respaldo periódico de la base de datos "reservas médicas mobile" cada 48 horas, almacenado en formato SQL en un disco duro. Los archivos de respaldo más recientes reemplazan a los anteriores, asegurando disponibilidad de datos actualizados para recuperación ante pérdida de información.
9) Políticas de Seguridad y Gestión de Accesos:
Definición de políticas de gestión de accesos que regulan los permisos y limitan el acceso a los recursos de la aplicación solo a usuarios autorizados. Estas políticas fortalecen la seguridad del sistema y minimizan el riesgo de accesos no autorizados.
Estas medidas establecen un sistema seguro y robusto, protegiendo los datos y servicios de la aplicación mediante múltiples capas de seguridad.


## 1. Gestión de Accesos y Permisos

### Control de Acceso Basado en Roles (RBAC)
- **Definición de Roles**: Asignación de roles específicos a cada miembro del equipo según sus responsabilidades.
  * Responsable: Administrador de Seguridad.
  * Frecuencia de Revisión: Semestral.
- **Principio de Menor Privilegio:** Concesión de acceso únicamente a lo necesario para completar tareas.
  * Responsable: Administrador de Seguridad.
  * Frecuencia de Revisión: Mensual.
- **Revisión Regular de Accesos**: Auditorías periódicas de permisos para asegurar la correcta asignación.
  * Responsable: Auditor Interno.
  * Frecuencia de Revisión: Trimestral.


## 2. Seguridad del Código y Repositorios

### Uso de Repositorios Privados
- Protección de la información del proyecto mediante repositorios privados.
  * Responsable: Líder de Desarrollo.
  * Frecuencia de Revisión: Continuo.

### Configuración de Autenticación y Autorización
- **Autenticación Multifactor (MFA)**: Requerida para acceder a sistemas y repositorios críticos.
  * Responsable: Administrador de Sistemas.
  * Frecuencia de Revisión: Anual.
- **Registros de Actividad**: Rastrear cambios y accesos en repositorios.
  * Responsable: Administrador de Sistemas.
  * Frecuencia de Revisión: Mensual.

## 3. Protección de Datos Sensibles

### Encriptación de Datos
- Encriptación de datos en tránsito y en reposo utilizando técnicas estándar.
  * Responsable: Ingeniero de Seguridad.
  * Frecuencia de Revisión: Anual.

### Políticas de Manejo de Datos
- Políticas para el manejo y protección de datos sensibles.
  * Responsable: Oficial de Cumplimiento.
  * Frecuencia de Revisión: Anual.

## 4. Procedimientos de Baja

### Procedimiento de Baja de Empleados
- **Desactivación de Accesos**: Inmediata desactivación de accesos y recuperación de credenciales.
  * Responsable: Recursos Humanos.
  * Frecuencia de Revisión: Inmediata tras la baja.
- **Recuperación de Equipos y Credenciales**: Asegurar la recuperación de equipos y credenciales.
  * Responsable: Recursos Humanos.
  * Frecuencia de Revisión: Inmediata tras la baja.

### Documentación y Transferencia de Conocimientos
- **Documentación Detallada**: Mantener documentación actualizada.
- **Transferencia de Conocimientos**: Planificación de la transferencia de responsabilidades.

## 5. Políticas Internas y Acuerdos

### Acuerdos de Confidencialidad
- Firmar acuerdos de confidencialidad y no competencia.
  * Responsable: Recursos Humanos.
  * Frecuencia de Revisión: Anual.

### Políticas de Seguridad de la Información
- Desarrollo y comunicación de políticas internas sobre seguridad.
  * Responsable: Oficial de Cumplimiento.
  * Frecuencia de Revisión: Anual.

## 6. Prevención y Monitoreo

### Sistema de Monitoreo
- Implementación de sistemas para detectar actividades sospechosas.
  * Responsable: Ingeniero de Seguridad.
  * Frecuencia de Revisión: Continuo.

### Capacitación en Seguridad
- Capacitación regular en seguridad de la información.
  * Responsable: Oficial de Cumplimiento.
  * Frecuencia de Revisión: Semestral.

## 7. Vulnerabilidades y Protección

### Vulnerabilidades Cubiertas
- **Acceso No Autorizado**: Prevención y protección de accesos no autorizados.
  * Responsable: Ingeniero de Seguridad.
  * Frecuencia de Revisión: Mensual.
- **Filtración de Datos**: Medidas para evitar la filtración de datos.
  * Responsable: Ingeniero de Seguridad.
  * Frecuencia de Revisión: Mensual.
- **Interrupciones en el Proyecto**: Procedimientos para manejar la salida de empleados y asegurar la continuidad.
  * Responsable: Gerente de Proyecto.
  * Frecuencia de Revisión: Anual.

## 8. Interrelación Ciberseguridad y Proyecto
### Requerimientos de Usuario
* Autenticación y autorización son críticas para la seguridad del acceso a la aplicación.
* Protección de datos sensibles debe ser una prioridad para la confianza del usuario.
* Políticas de Seguridad no Solicitadas
* Autenticación Multifactor (MFA): Aunque los usuarios no lo soliciten, su implementación es esencial como buena práctica de ciberseguridad.

## Interrelación Ciberseguridad y Programación
* Desarrollo de Autenticación: Utilizar Auth0 o JWT para la autenticación de usuarios, basándose en la capacidad de manejar sesiones de forma segura y permitir la escalabilidad.
* Implementación de Autorización: Establecer perfiles de usuario y permisos adecuados para restringir el acceso según las funciones.

## 9. Video
> [Fundamentación y desarrollo de la autenticación y autorización](https://github.com/ReservasMedicasMobile/ReservasMedicasMobile/wiki/Videos-App-Reservas-Medicas)

## 10. Interrelación Ciberseguridad y Testing
### Planificación de Casos de Prueba
Para garantizar que las políticas de seguridad se implementen adecuadamente, se han planificado los siguientes casos de prueba, asignando frecuencia y responsables:

### Caso de Prueba: Validación de Autenticación Multifactor (MFA)
* Descripción: Verificar que el sistema requiera autenticación multifactor para acceder a recursos críticos.
* Frecuencia: Mensual.
* Responsable: Ingeniero de QA.

### Caso de Prueba: Revisión de Permisos de Acceso
* Descripción: Realizar una auditoría de accesos para asegurar que los permisos asignados cumplan con el principio de menor privilegio.
* Frecuencia: Trimestral.
* Responsable: Auditor Interno.

### Caso de Prueba: Encriptación de Datos Sensibles
* Descripción: Comprobar que todos los datos sensibles estén encriptados tanto en tránsito como en reposo.
* Frecuencia: Anual.
* Responsable: Ingeniero de Seguridad.

### Caso de Prueba: Detección de Actividades Sospechosas
* Descripción: Evaluar el sistema de monitoreo para garantizar que detecte y registre actividades inusuales.
* Frecuencia: Mensual.
* Responsable: Ingeniero de Seguridad.

### Caso de Prueba: Procedimiento de Baja de Empleados
* Descripción: Verificar que los accesos de los empleados dados de baja se desactiven de inmediato.
* Frecuencia: Inmediato tras la baja.
* Responsable: Recursos Humanos.

# Plan de Seguridad

   En el marco del proyecto **ReservasMedicasMobile**, se implementarán políticas de seguridad alineadas con las normativas vigentes, con el objetivo de garantizar la protección de los datos personales de los usuarios, en cumplimiento con la Ley 25.326 de Protección de los Datos Personales.

   En particular, se hará énfasis en el manejo adecuado y responsable de la información sensible, ajustándonos a los principios de licitud, buena fe y transparencia en la recolección y uso de datos. Asimismo, se tendrá en cuenta el cumplimiento de los artículos 3º y 4º de la mentada normativa, que establece sanciones en caso de que se vulneren los derechos de privacidad de las personas.

   Se establecerá una política de contraseñas que exigirá el uso de combinaciones complejas, compuestas por al menos ocho caracteres, incluyendo letras mayúsculas, minúsculas, números y caracteres especiales. Este tipo de medidas previenen ataques de fuerza bruta y aseguran que el acceso a las cuentas de los usuarios sea seguro.

   En cuanto al control de acceso basado en roles (RBAC) será fundamental para definir y limitar las operaciones que cada tipo de usuario puede realizar en el sistema, de modo que se protejan los datos sensibles de acceso no autorizado en línea con los principios establecidos en la Ley 24.240 de Defensa del Consumidor, la cual protege a los usuarios frente al uso inadecuado de sus datos.

   En cuanto a la navegación y uso del sistema, se observarán los lineamientos establecidos por la Resolución 424/2020 de la Secretaría de Comercio Interior, la cual obliga a incluir un Botón de Arrepentimiento (cancelación) en toda plataforma que ofrezca productos o servicios. Este botón permitirá al usuario revocar cualquier turno dentro de los 10 días posteriores, sin necesidad de justificación y con el simple acceso a una funcionalidad fácilmente visible en la interfaz.

   Para la autenticación de usuarios en ReservasMedicasMobile, se ha decidido implementar JWT (JSON Web Tokens). El uso de JWT permite que los usuarios se autentiquen de manera segura en cada solicitud que realicen al servidor, ya que el token se envía junto con las peticiones HTTP. El servidor valida el token y, de ser correcto, permite el acceso a los recursos solicitados. Esta metodología asegura que solo los usuarios con los permisos adecuados puedan acceder a información confidencial o realizar operaciones críticas dentro del sistema.

