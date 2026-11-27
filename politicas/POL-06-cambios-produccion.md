POL-06 — Política de cambios en producción
Objetivo: Evitar errores, interrupciones y modificaciones no autorizadas en los sistemas que utiliza la empresa.

Alcance: Aplica a PostgreSQL y MongoDB en el ambiente de producción, de acuerdo con la definición de ambiente establecida en la Unidad I.

Regla: Todo cambio en producción debe contar con una solicitud que explique qué se modificará y por qué. Antes de realizarlo, debe ser aprobado por el propietario de los datos o responsable del sistema. Durante el cambio, el DBA debe registrar las actividades realizadas y, al finalizar, comprobar que el sistema funcione correctamente.

Responsable: El propietario de los datos o responsable del sistema aprueba los cambios y el DBA los ejecuta y documenta.

Excepciones: Los cambios urgentes para corregir fallas de seguridad o disponibilidad pueden recibir una autorización de emergencia, pero deben documentarse y revisarse posteriormente.

Evidencia: Bitácora de cambios de privilegios y estructura de LAB-01, Actividad 6, y tabla auditoria.cambios_clientes de LAB-01, Parte B. Actualmente no existe un registro formal de todas las solicitudes y aprobaciones de cambios en producción.

Revisión: Cada seis meses y después de un cambio importante.