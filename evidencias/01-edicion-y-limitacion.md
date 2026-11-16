## Actividad 1 — Lo que no existe en esta edición

### 1. ¿Qué edición de MongoDB estás usando? ¿Qué evidencia lo demuestra?
Estoy utilizando MongoDB Community 8.0.6, usando el comando db.version(), que muestra la versión instalada.

### 2. ¿A dónde escribe tu servidor su bitácora? ¿Cómo lo sabes?
C:\Program Files\MongoDB\Server\8.0\log\mongod.log

Usando db.serverCmdLineOpts().parsed, donde aparece la ruta dentro del apartado systemLog.

### 3. Según REF-U3-04, ¿qué cuatro categorías de eventos registraría la auditoría nativa?
 Eventos de autenticación, eventos de autorización, relacionados con los permisos de los usuarios, cambios en la configuración  y operaciones realizadas sobre los datos, como consultas, inserciones, actualizaciones y eliminaciones.
### 4. ¿Qué tendría que evaluar una organización antes de licenciar Enterprise o migrar a Atlas solo para obtener auditoría?

La organización tendría que revisar si realmente necesita tener una auditoría más completa y si vale la pena pagar por ella. También debería considerar los costos, la cantidad de información que necesita registrar, la seguridad de los datos y los beneficios que obtendría. 