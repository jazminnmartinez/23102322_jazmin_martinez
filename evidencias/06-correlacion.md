## Actividad 6 — Correlacionar un cambio de configuración con su autor

### 1. ¿Qué usuario cambió la configuración del perfilador? ¿Qué dos eventos lo demuestran?
El usuario que cambió la configuración fue admin, el primero muestra que se modificó la configuración del perfilador (Profiler settings changed) y el segundo muestra que el usuario admin se autenticó correctamente usando la misma conexión, conn27. 

### 2. ¿Qué condición debe cumplirse para que esta correlación sea válida?
Los dos eventos deben pertenecer a la misma ejecución del servidor, no debe haber ocurrido un reinicio de MongoDB entre ellos, si el servidor se reinicia, los identificadores de conexión pueden volver a empezar y podríamos relacionar eventos que en realidad no pertenecen a la misma conexión.

### 3. ¿Por qué es relevante que quede registrado un cambio de configuración del propio mecanismo de registro?
Porque así podemos saber cuándo alguien modifica la forma en que se registran las operaciones y quién fue el responsable, esto es importante para detectar cambios no autorizados.