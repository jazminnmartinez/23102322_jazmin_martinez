POL-01 — Política de acceso
Objetivo: Evitar que personas no autorizadas puedan consultar o modificar información de los clientes.

Alcance: Aplica a las bases de datos PostgreSQL y MongoDB, incluyendo las tablas de clientes, auditoría y registros del sistema.

Regla: Todo usuario que necesite acceso debe solicitarlo indicando el motivo y los permisos que necesita. El propietario del dato debe aprobar la solicitud y el DBA debe otorgar los permisos. Los accesos se revisarán cada tres meses para comprobar que los usuarios todavía los necesitan.

Responsable: Gerencia Comercial aprueba los accesos a los datos de clientes y el DBA se encarga de otorgarlos.

Excepciones: En casos urgentes, el DBA puede otorgar acceso temporal, pero debe contar con autorización del responsable de seguridad y dejar evidencia de la aprobación.

Evidencia: Bitácora de cambios de privilegios de LAB-01, Actividad 6, y registro de solicitudes aprobadas. Actualmente no existe un registro formal de todas las solicitudes de acceso.

Revisión: Cada tres meses.