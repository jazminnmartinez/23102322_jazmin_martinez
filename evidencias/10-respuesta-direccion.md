## Actividad 10 — Responder a Dirección

### 1. ¿Quién cambió el RFC de María García en la Actividad 2? ¿Y en la Actividad 3?
En la actividad 2 no hay evidencia, el perfilador estaba apagado (was: 0) y no se guardaron operaciones en system.profile. Y en la actividad 3, el cambio lo realizó el usuario app_ventas, según el registro update de system.profile.
### 2. ¿Cuándo y desde qué aplicación?
En la actividad 2 no hay evidencia con esta edición, no se registró la operación y en la actividad 3 el cambio se registró a las 22:52:45.909, desde la aplicación app-ventas-web, en el equipo local 127.0.0.1.
### 3. ¿Qué valor tenía antes?
En la actividad 2 no hay evidencia con esta edición, porque el perfilador estaba desactivado y no se conservó el valor anterior y en la actividad 3 system.profile registró la operación y el valor nuevo, pero no conserva automáticamente el valor anterior del RFC.
### 4. ¿Cambió alguien los privilegios de app_ventas?
Sí, en la Actividad 7 se comprobó que los privilegios cambiaron primero tenía el rol readWrite y después tenía dbAdmin y readWrite, pero no hay evidencia con esta edición que permita identificar quién realizó el cambio ni cuándo ocurrió, porque no apareció el comando grantRolesToUser en system.profile ni en la bitácora.