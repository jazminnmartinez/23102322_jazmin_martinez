POL-05 — Política de uso de datos sensibles
Objetivo: Proteger los datos personales de los clientes y evitar que sean consultados o utilizados sin una razón válida.

Alcance: Aplica a nombres, correos, teléfonos, RFC, edades, ciudades y códigos postales almacenados en PostgreSQL y MongoDB, así como a los registros que puedan contener estos datos.

Regla: Solo el personal autorizado podrá consultar datos personales y deberá tener una justificación relacionada con sus actividades. Cuando sea posible, se utilizarán vistas que oculten información sensible, como la vista enmascarada para soporte. Los accesos y modificaciones deberán quedar registrados para poder revisarlos.

Responsable: Gerencia Comercial autoriza el uso de los datos de clientes, el responsable de seguridad supervisa su protección y el DBA administra los permisos.

Excepciones: El acceso extraordinario podrá autorizarse cuando exista una necesidad de investigación o atención de un incidente, dejando registrada la justificación y la persona que lo aprobó.

Evidencia: Vista enmascarada para soporte y tabla auditoria.cambios_clientes de LAB-01, Parte B. Los registros de acceso se consultan en las bitácoras de PostgreSQL y MongoDB. Actualmente no existe un registro formal de todas las justificaciones de consulta.

Revisión: Cada tres meses.