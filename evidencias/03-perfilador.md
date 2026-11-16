### Actividad 3 — Activar el perfilador y registrar operaciones

| # | op | Usuario | Cliente | Aplicación | Momento | Qué hizo | Documentos afectados |
|---|---|---|---|---|---|---|---|
| 1 | query | app_ventas@comercial | 127.0.0.1 | app-ventas-web | 22:52:45.906 | Buscó clientes de Culiacán y mostró sus nombres y ciudades. | Revisó 5 documentos y devolvió 3 resultados. |
| 2 | update | app_ventas@comercial | 127.0.0.1 | app-ventas-web | 22:52:45.909 | Actualizó el RFC del cliente con _id: 3. | Modificó 1 documento. |
| 3 | remove | app_ventas@comercial | 127.0.0.1 | app-ventas-web | 22:52:45.915 | Eliminó al cliente con _id: 2. | Eliminó 1 documento. |

### 1. ¿Puedes saber cuál era el RFC antes del cambio con la información de system.profile?
No, porque system.profile muestra el valor nuevo del RFC que se colocó en la actualización, pero no guarda el valor que tenía antes. 

### 2. ¿Puedes saber qué datos tenía el documento eliminado?
No, el perfilador muestra que se eliminó el documento con _id: 2, pero no guarda todos los datos que tenía antes de eliminarlo. 

### 3. A diferencia de log_statement = 'mod' en PostgreSQL, el nivel 2 sí registró la consulta. ¿Qué ventaja y qué riesgo tiene eso?
La ventaja es que podemos tener un registro más completo de lo que hacen los usuarios, incluyendo las consultas, actualizaciones y eliminaciones y el riesgo es que se genera mucha información, ocupa espacio y puede registrar datos que deberían mantenerse privados.

### 4. ¿Por qué el campo user incluye @comercial?
Porque muestra tanto el nombre del usuario como la base de datos en la que está autenticadon, app_ventas es el usuario y comercial es la base de datos donde tiene acceso.