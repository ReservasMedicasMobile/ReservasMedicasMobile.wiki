# Políticas de Seguridad y Gestión de Accesos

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

## 9. Video de Elección y Fundamentación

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
