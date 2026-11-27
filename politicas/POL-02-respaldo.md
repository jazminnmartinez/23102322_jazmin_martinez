POL-02 — Política de respaldo
Objetivo: Evitar la pérdida de información por fallas del servidor, errores humanos o problemas en las bases de datos.

Alcance: Aplica a PostgreSQL, MongoDB, las tablas de clientes, auditoría, solicitudes de cambio y configuraciones importantes.

Regla: La información de las bases de datos deberá respaldarse diariamente. Los respaldos deben conservarse en una ubicación diferente al servidor principal. El DBA deberá comprobar periódicamente que los respaldos estén completos y puedan utilizarse para recuperar la información.

Responsable: El DBA se encarga de organizar y verificar los respaldos. El propietario de los datos decide qué información debe conservarse.

Excepciones: Cualquier cambio en la frecuencia de los respaldos debe ser autorizado por el responsable del sistema y el propietario de los datos.

Evidencia: Actualmente no existe un registro formal de respaldos y pruebas de recuperación en las actividades realizadas. Se deberá crear una bitácora de respaldos y verificaciones.

Revisión: Cada seis meses.