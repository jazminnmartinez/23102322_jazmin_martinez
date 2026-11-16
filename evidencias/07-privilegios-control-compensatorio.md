## Actividad 7 — Cambios de privilegios: el límite más importante

### 1. ¿Por qué un cambio de privilegios es uno de los eventos auditables más importantes?
Porque los privilegios determinan qué puede hacer cada usuario dentro de la base de datos, si alguien agrega permisos sin autorización, podría modificar información o realizar acciones que antes no podía. 

### 2. ¿Con qué frecuencia tomarías instantáneas? ¿Qué factores influyen?
Tomaría instantáneas una vez al día y también cada vez que se realice un cambio importante en los permisos de los usuarios, la frecuencia dependería de qué tan importante sea la información.

### 3. ¿Quién debería poder escribir en auditoria.instantaneas_privilegios?
Solamente el personal autorizado para administrar la auditoría, como el responsable de seguridad o el DBA encargado. 

### 4. Redacta en tres líneas cómo comunicarías esta limitación a Dirección.
MongoDB Community permite registrar consultas y cambios en los datos, pero no registra directamente quién modifica los permisos de los usuarios. para controlar esos cambios, es necesario guardar instantáneas, esto ayuda a detectar modificaciones, aunque no permite saber con exactitud quién las realizó ni el momento preciso.