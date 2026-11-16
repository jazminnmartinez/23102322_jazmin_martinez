## Informe — LAB-02: Trazabilidad en MongoDB Community
### 1. Despliegue, edición y limitación
Se desplegó MongoDB Community 8.0.6 en Windows y se verificó que el servicio estuviera funcionando, se comprobó la versión con db.version() y se revisó la información del servidor mediante buildInfo y serverCmdLineOpts().

Se verificó que la edición Community no cuenta con auditoría nativa, para comprobarlo se revisó la edición instalada y la información de sus módulos. Por eso, en el laboratorio se utilizaron el perfilador de base de datos y la bitácora de mongod como mecanismos de trazabilidad, aunque no sustituyen una auditoría completa.
### 2. Perfilador
Se utilizaron diferentes configuraciones del perfilador:
- Nivel 0: desactivado. No registra operaciones en system.profile.
- Nivel 2: registra todas las operaciones, incluidas las consultas y modificaciones.
- Nivel 1 con filtro: registra únicamente las operaciones indicadas en el filtro, como insert, update y remove.
En el nivel 2 se identificaron consultas, actualizaciones y eliminaciones realizadas por app_ventas, también se obtuvo información del usuario, la aplicación, la dirección del cliente y el momento de la operación.

### 3. Bitácora de mongod
La bitácora se configuró para escribirse en:

C:\Program Files\MongoDB\Server\8.0\log\mongod.log

Se verificó que registrara accesos exitosos y fallidos, incluyendo mensajes como Successfully authenticated y Failed to authenticate, lLa bitácora ayuda a conocer accesos y ciertos cambios administrativos, pero no registra todas las operaciones ni todos los cambios de privilegios.
### 4. Privilegios
En la Actividad 7 se compararon dos instantáneas de privilegios de app_ventas, primero tenía el rol readWrite y después tenía los roles dbAdmin y readWrite.
Esta comparación permitió detectar que hubo un cambio en sus permisos, no se encontró el comando grantRolesToUser en system.profile ni en la bitácora, por eso, no se pudo determinar quién realizó el cambio ni cuándo ocurrió exactamente. 
Se observó que los registros obtenidos mediante getLog se encuentran en memoria y se pierden al reiniciar el servidor, también se comprobó que, después de reiniciar, el perfilador volvió al nivel 0 y que system.profile conservó solamente dos registros.

### 6. Comparación
En la Actividad 9 se comparó PostgreSQL con MongoDB Community y MongoDB Enterprise/Atlas.

PostgreSQL permitió registrar conexiones, modificaciones y cambios de privilegios mediante su bitácora; además, el disparador de auditoría conservó los valores anteriores y nuevos de los datos.

MongoDB Community permitió observar consultas y modificaciones mediante el perfilador, así como accesos y ciertos eventos administrativos mediante la bitácora, pero, no permitió identificar directamente quién cambió los privilegios de app_ventas ni conservar el valor anterior del RFC.

MongoDB Enterprise y Atlas cuentan con auditoría nativa, pero en este laboratorio solamente se documentaron sus capacidades, no se realizaron pruebas prácticas con esas ediciones.
### 7. Recomendación
Para una organización que necesite auditar cambios de privilegios en MongoDB, recomendaría utilizar MongoDB Enterprise con auditoría nativa, siempre que se verifique que la versión y configuración elegidas registren los eventos de administración de usuarios y roles que la organización necesita.

La auditoría nativa de Enterprise puede proporcionar evidencia más completa de los cambios de privilegios, pero antes de implementarla se deben comprobar los eventos disponibles, configurar las políticas de auditoría y probar que se registren el usuario, la acción y el momento del cambio.

### 20. Preguntas de reflexión
#### 1. ¿Por qué el perfilador no debe presentarse como un mecanismo de auditoría de seguridad?
Porque su objetivo principal es observar el comportamiento y rendimiento de las operaciones de la base de datos, no registra todos los eventos de seguridad ni garantiza identificar quién realizó cada cambio.

#### 2. ¿Por qué el perfilador sí aporta trazabilidad aunque no sea auditoría?
Porque permite conocer qué operaciones se realizaron, qué usuario las ejecutó, desde qué aplicación, en qué momento y cuántos documentos fueron afectados. 

#### 3. ¿Qué riesgo introduce el nivel 2 al registrar filtros de consultas que pueden contener datos personales?
Puede almacenar información sensible incluida en las consultas, como datos de clientes o criterios de búsqueda, si esos registros no están protegidos, personas no autorizadas podrían acceder a información privada. 

#### 4. ¿Qué diferencia hay entre detectar un cambio y atribuirlo a alguien?
Detectar un cambio significa comprobar que un dato o permiso era diferente antes y después, atribuirlo significa contar con evidencia suficiente para identificar quién realizó la acción y cuándo.

#### 5. ¿Por qué reconocer una limitación técnica es parte del trabajo profesional del DBA?
Porque un DBA debe informar con honestidad qué información puede demostrar y cuál no, reconocer las limitaciones evita presentar conclusiones sin evidencia y permite proponer controles adicionales para mejorar la seguridad.


