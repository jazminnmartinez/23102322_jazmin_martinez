## Actividad 5 — Accesos en la bitácora de mongod

### 1. ¿Qué campo distingue un acceso fallido de uno exitoso?
El campo msg permite distinguirlos, cuando el acceso es correcto aparece Successfully authenticated, y cuando falla aparece Failed to authenticate. 

### 2. ¿Qué diferencia hay entre el error de contraseña incorrecta y el de usuario inexistente? ¿Por qué el cliente recibe el mismo mensaje en ambos casos?
La diferencia es que en el primer intento el usuario app_ventas sí existe, pero la contraseña es incorrecta. En el segundo, el usuario usuario_inexistente no está registrado en la base de datos, muestra el mismo mensaje para no revelar información sobre qué usuarios existen y así mantener la seguridad.

### 3. ¿Por qué el nombre de la aplicación del intento fallido es mongosh 2.10.0 y no app-ventas-web?
Porque los intentos fallidos se hicieron directamente desde la terminal usando mongosh, sin indicar el nombre de la aplicación app-ventas-web en la conexión, por eso MongoDB registra el nombre del cliente que hizo el intento, que en este caso es mongosh 2.10.0.