POL-03 — Política de retención
Objetivo: Evitar que la información se conserve más tiempo del necesario y reducir el riesgo de exposición de datos personales.

Alcance: Aplica a los datos de clientes de PostgreSQL y MongoDB, así como a las bitácoras de accesos, modificaciones, privilegios y auditorías.

Regla: Los datos y registros se conservarán de acuerdo con los periodos establecidos en el catálogo de conservación de la Actividad 5. Antes de eliminar cualquier registro de auditoría, se deberá comprobar que no esté relacionado con una investigación o incidente pendiente. Cuando existan datos personales, se deberá revisar si corresponde eliminarlos o anonimizar los registros, sin perder evidencia que todavía deba conservarse.

Responsable: El propietario de los datos decide los periodos de conservación y el DBA ejecuta las acciones autorizadas.

Excepciones: Si existe una investigación, incidente o posible obligación legal, la eliminación podrá detenerse con autorización del responsable de seguridad y del área jurídica.

Evidencia: Tabla de conservación de bitácoras de la Actividad 5 y registros de auditoría auditoria.cambios_clientes. Actualmente no existe una bitácora formal de eliminación de registros.

Revisión: Cada seis meses.