 
   En el marco del proyecto **ReservasMedicasMobile**, se implementarán políticas de seguridad alineadas con las normativas vigentes, con el objetivo de garantizar la protección de los datos personales de los usuarios, en cumplimiento con la Ley 25.326 de Protección de los Datos Personales.

   En particular, se hará énfasis en el manejo adecuado y responsable de la información sensible, ajustándonos a los principios de licitud, buena fe y transparencia en la recolección y uso de datos. Asimismo, se tendrá en cuenta el cumplimiento de los artículos 3º y 4º de la mentada normativa, que establece sanciones en caso de que se vulneren los derechos de privacidad de las personas.

   Se establecerá una política de contraseñas que exigirá el uso de combinaciones complejas, compuestas por al menos ocho caracteres, incluyendo letras mayúsculas, minúsculas, números y caracteres especiales. Este tipo de medidas previenen ataques de fuerza bruta y aseguran que el acceso a las cuentas de los usuarios sea seguro.

   En cuanto al control de acceso basado en roles (RBAC) será fundamental para definir y limitar las operaciones que cada tipo de usuario puede realizar en el sistema, de modo que se protejan los datos sensibles de acceso no autorizado en línea con los principios establecidos en la Ley 24.240 de Defensa del Consumidor, la cual protege a los usuarios frente al uso inadecuado de sus datos.

   En cuanto a la navegación y uso del sistema, se observarán los lineamientos establecidos por la Resolución 424/2020 de la Secretaría de Comercio Interior, la cual obliga a incluir un Botón de Arrepentimiento en toda plataforma que ofrezca productos o servicios. Este botón permitirá al usuario revocar cualquier turno dentro de los 10 días posteriores a la compra, sin necesidad de justificación y con el simple acceso a una funcionalidad fácilmente visible en la interfaz.

   Para la autenticación de usuarios en ReservasMedicasMobile, se ha decidido implementar JWT (JSON Web Tokens). El uso de JWT permite que los usuarios se autentiquen de manera segura en cada solicitud que realicen al servidor, ya que el token se envía junto con las peticiones HTTP. El servidor valida el token y, de ser correcto, permite el acceso a los recursos solicitados. Esta metodología asegura que solo los usuarios con los permisos adecuados puedan acceder a información confidencial o realizar operaciones críticas dentro del sistema.

