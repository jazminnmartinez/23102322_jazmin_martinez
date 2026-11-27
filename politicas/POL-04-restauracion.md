POL-04 — Política de restauración
Objetivo: Recuperar la información cuando ocurra una falla, pérdida de datos o modificación incorrecta.

Alcance: Aplica a las bases de datos PostgreSQL y MongoDB, tanto a la información de clientes como a los registros de auditoría.

Regla: Toda restauración deberá contar con una solicitud que explique el problema y la información que se necesita recuperar. El propietario de los datos o responsable del sistema debe autorizarla y el DBA debe ejecutarla. Después de la restauración, se deberá comprobar que la información recuperada esté completa y funcione correctamente.

Responsable: El propietario de los datos o responsable del sistema autoriza la restauración y el DBA la ejecuta.

Excepciones: En una emergencia que afecte la disponibilidad del servicio, se podrá solicitar autorización urgente al responsable del sistema, dejando evidencia de la decisión.

Evidencia: Actualmente no existe un registro formal de solicitudes de restauración ni de pruebas de recuperación en LAB-01 a LAB-03. Se deberá crear un registro de restauraciones.

Revisión: Cada seis meses y después de una restauración importante.