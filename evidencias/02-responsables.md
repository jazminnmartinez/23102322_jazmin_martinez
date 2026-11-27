 ### Actividad 2 — Propietarios, custodios y usuarios

| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos | Quién aprueba correcciones |
|---|---|---|---|---|---|
| `comercial.public.clientes` (PostgreSQL) | Gerente del área comercial | DBA | Personal de ventas y soporte autorizado | Gerente del área comercial | Gerente del área comercial |
| `auditoria.cambios_clientes` (PostgreSQL) | Responsable de auditoría | DBA | Auditor y personal autorizado de seguridad | Responsable de auditoría | Responsable de auditoría, con autorización del área comercial |
| Bitácora de PostgreSQL | Responsable de seguridad de la información | DBA | DBA y personal de auditoría autorizado | Responsable de seguridad de la información | Responsable de seguridad de la información |
| `comercial.clientes` (MongoDB) | Gerente del área comercial | Administrador de MongoDB | Personal de ventas y soporte autorizado | Gerente del área comercial | Gerente del área comercial |
| `comercial.system.profile` (MongoDB) | Responsable de seguridad de la información | Administrador de MongoDB | DBA y personal técnico autorizado | Responsable de seguridad de la información | Responsable de seguridad de la información |

#### 1. ¿Por qué el propietario de auditoria.cambios_clientes no debería ser el mismo que opera clientes?
Porque no sería correcto que la misma persona pudiera modificar los datos de los clientes y también controlar los registros que muestran esos cambios. Es mejor que la auditoría esté bajo la responsabilidad de otra persona para evitar que se oculten modificaciones o se altere la información sin que nadie se dé cuenta.

#### 2. ¿Quién debería poder leer las bitácoras y la vista dba.bitacora? Relaciónalo con lo observado en el LAB-01 (secretos en la bitácora).
Solamente el DBA y el personal de auditoría o seguridad que tenga autorización deberían poder consultar las bitácoras. En el LAB-01 observamos que los registros pueden contener información sensible, como datos de usuarios o consultas realizadas. Por eso no cualquier empleado debería tener acceso, ya que podría ver información privada.

#### 3. ¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada? Relaciónalo con el problema inicial de la unidad.
Cuando nadie es responsable de un dato, los errores pueden quedarse sin corregir porque nadie se encarga de revisarlos. También puede ocurrir que varias personas hagan cambios sin autorización o que nadie sepa quién debe solucionar un problema. Esto se relaciona con el problema inicial de la unidad, donde la falta de organización y responsables provoca errores y pérdida de confianza en la información.