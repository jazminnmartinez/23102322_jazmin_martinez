# Expediente de auditoría interna — Base comercial

## 1. Alcance

Este expediente reúne la revisión de auditoría y gobierno de la base comercial realizada en los laboratorios LAB-01, LAB-02 y LAB-03.

- Sistemas: PostgreSQL 16 y MongoDB Community.
- Base de datos: comercial.
- Despliegue: PostgreSQL en Windows; despliegue de MongoDB según el README de LAB-02.
- Periodo de los eventos de práctica:** 25 de octubre de 2026. La exportación de la bitácora de LAB-03 se realizó posteriormente.
- Objetivo: documentar los accesos, cambios, controles de auditoría, responsables y limitaciones encontrados.

## 2. Configuración de auditoría (A3)

En LAB-01 se configuró PostgreSQL para registrar conexiones, desconexiones y sentencias SQL mediante `log_connections`, `log_disconnections`, `log_line_prefix` y `log_statement`.

También se creó un disparador llamado `trg_auditoria_clientes`, que guarda los valores anteriores y posteriores de los registros modificados.

En LAB-02 se utilizó el perfilador de MongoDB Community para registrar consultas, actualizaciones y eliminaciones. También se revisó la bitácora de `mongod`.

**Evidencias disponibles:**
- `E1-configuracion-registro.txt`: configuración actual de PostgreSQL.
- `E3-disparadores.txt`: estado de los disparadores.
- `E4-muestra-auditoria.txt`: muestra de eventos de la tabla de auditoría.
- `E5-bitacora-postgresql.log`: bitácora exportada.
- `E5-hash.txt`: hash SHA-256 de la bitácora.

## 3. Bitácora interpretada (A3, A5)

### Evento 1. Cambio del RFC de María García

- **Quién:** `app_ventas`.
- **Cuándo:** 25 de octubre de 2026, 22:50:52.903 UTC.
- **Desde dónde:** `127.0.0.1`.
- **Aplicación:** `app-ventas-web`.
- **Qué ocurrió:** se actualizó el RFC del cliente con ID 3.
- **Tipo:** modificación de datos.
- **Prueba:** LAB-01, Actividad 12, `id_evento = 1`.
- **Valores:** cambió de `GAMA780912XYZ` a `GAMA780912ZZZ`.

### Evento 2. Desactivación del disparador de auditoría

- **Quién:** `postgres`.
- **Cuándo:** durante la Actividad 14; la guía no proporciona una hora exacta para este evento.
- **Desde dónde:** sesión local de administrador (`psql`).
- **Qué ocurrió:** se desactivó `trg_auditoria_clientes`, se modificó el RFC a `GAMA780912GHI` y después se volvió a activar el disparador.
- **Tipo:** cambio de configuración del mecanismo de auditoría y modificación de datos.
- **Prueba:** LAB-01, Actividad 14, líneas de bitácora correspondientes a `DISABLE TRIGGER`, `UPDATE` y `ENABLE TRIGGER`.
- **Resultado:** el cambio no quedó registrado en la tabla de auditoría.

### Evento 3. Cambio de configuración del perfilador de MongoDB

- **Quién:** `admin`.
- **Cuándo:** 25 de octubre de 2026, 22:52:56.999 UTC.
- **Desde dónde:** `127.0.0.1`.
- **Qué ocurrió:** se modificó la configuración del perfilador de la base comercial.
- **Tipo:** cambio de configuración.
- **Prueba:** LAB-02, Actividad 6, evento `Profiler settings changed`, relacionado mediante el contexto `conn31` con la autenticación de `admin`.

### Evento 4. Actualización registrada en MongoDB

- **Quién:** `app_ventas@comercial`.
- **Cuándo:** 25 de octubre de 2026, 22:52:45.909 UTC.
- **Desde dónde:** `127.0.0.1`.
- **Aplicación:** `app-ventas-web`.
- **Qué ocurrió:** se actualizó el RFC del documento con `_id = 3` a `GAMA780912XYZ`.
- **Tipo:** modificación de datos.
- **Prueba:** LAB-02, Actividad 3, documento de `system.profile`.

### Incidente sin evidencia

En LAB-01, Actividad 3, se modificó el RFC a `GAMA780912XXX` cuando la bitácora todavía no estaba configurada. No fue posible demostrar quién realizó ese cambio.

En LAB-02, Actividad 2, también se modificó el RFC a `GAMA780912XXX` con el perfilador apagado. La operación no quedó registrada en `system.profile`.

Estos casos demuestran que un evento que no se registró en su momento no puede reconstruirse con certeza después.

## 4. Elementos de gobierno (A1, A2)

Se definieron los siguientes responsables:

- **Gerencia Comercial:** propietaria de los datos de clientes.
- **DBA:** responsable técnico de las bases de datos.
- **Ventas y soporte:** usuarios que acceden a la información según sus funciones.
- **Responsable de auditoría:** encargado de revisar los registros y verificar los cambios.

También se elaboró un catálogo de datos y un diccionario para identificar las columnas, su uso y clasificación.

**Evidencias:**
- `02-responsables.md`
- `04-catalogo.md`
- `03-diccionario.md`
- `diccionario-clientes.csv`

## 5. Conservación (A3)

Se propusieron plazos de conservación para las bitácoras y registros de auditoría, considerando su importancia y el uso que tienen para futuras revisiones.

Los archivos deben mantenerse protegidos contra modificaciones y accesos no autorizados. También se propuso utilizar hashes SHA-256 para comprobar su integridad.

Los plazos son criterios propuestos para el laboratorio y deben ser confirmados por las áreas responsables.

**Evidencia:** `05-conservacion.md`, `E5-bitacora-postgresql.log` y `E5-hash.txt`.

## 6. Políticas (A4)

Se documentaron seis políticas para el manejo de la información:

- POL-01: Control de accesos.
- POL-02: Respaldos.
- POL-03: Conservación de información.
- POL-04: Restauración.
- POL-05: Protección de datos sensibles.
- POL-06: Cambios en producción.

Estas políticas buscan mantener la información protegida y establecer responsabilidades para administrar los sistemas.

**Evidencia:** [indicar el archivo real que contiene las seis políticas y agregar sus registros de aprobación, si existen].

## 7. Conciliación de cambios (A5)

Se compararon los cambios registrados en PostgreSQL con las solicitudes de autorización.

- **CAM-2026-014:** agregar la columna `canal_alta`; cuenta con autorización.
- **Desactivar `trg_auditoria_clientes`:** no se identificó un folio de autorización.
- **GRANT UPDATE a `app_ventas`:** requiere revisar su autorización.

La desactivación del disparador es un hallazgo importante porque permitió modificar información sin que el cambio quedara registrado en la tabla de auditoría.

En MongoDB Community, los cambios de privilegios no quedaron registrados directamente. Se utilizaron instantáneas para detectar diferencias, pero estas no permiten identificar quién realizó el cambio ni la hora exacta.

**Evidencias:** `06-conciliacion.md`, tabla `gobierno.solicitudes_cambio` y bitácora de PostgreSQL. Para MongoDB: LAB-02, Actividad 7.

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
|---|---|---|---|---|---|---|
| H-01 | Se encontraron correos duplicados y datos inválidos en clientes. | Actividad 1 | Media | Puede afectar la calidad de la información. | Revisar y validar los registros. | Gerencia Comercial |
| H-02 | Se desactivó el disparador y se modificó un dato sin registro en la tabla de auditoría. | LAB-01, Actividad 14 | Alta | Se pierde trazabilidad del cambio. | Restringir la administración del disparador y enviar bitácoras a un sistema externo. | Responsable de auditoría y DBA |
| H-03 | Se encontró un permiso UPDATE que requiere confirmar su autorización. | LAB-03, Actividad 7 | Media | Puede permitir modificaciones no autorizadas. | Comparar con la matriz de roles y revisar el permiso. | Gerencia Comercial y DBA |
| H-04 | La lectura de datos sensibles no quedó registrada con la configuración utilizada. | LAB-01, Actividad 15 | Media | No se puede demostrar quién consultó esos datos mediante esa evidencia. | Evaluar pgaudit u otro mecanismo de registro de lecturas. | Responsable de auditoría |
| H-05 | MongoDB Community no registró directamente los cambios de privilegios. | LAB-02, Actividad 7 | Media | No se puede atribuir el cambio a un usuario con las fuentes utilizadas. | Mantener instantáneas y evaluar auditoría nativa en otra edición. | Responsable de seguridad |

Los hallazgos permanecen abiertos hasta que se presente evidencia de su corrección o aceptación formal del riesgo.

## 9. Limitaciones conocidas y riesgos aceptados (A6)

Durante los laboratorios se identificaron estas limitaciones:

- MongoDB Community no cuenta con la auditoría nativa de MongoDB Enterprise.
- El perfilador de MongoDB permite observar operaciones, pero no sustituye una auditoría de seguridad.
- Sin `pgaudit` o un mecanismo alternativo, las lecturas de datos sensibles no quedan registradas con `log_statement = 'mod'`.
- Un administrador con privilegios suficientes puede desactivar o modificar los mecanismos de auditoría.
- Las instantáneas de privilegios de MongoDB permiten detectar diferencias, pero no identificar por sí solas quién realizó el cambio.
- La configuración actual de PostgreSQL no demuestra que haya permanecido igual durante todo el periodo revisado.

La auditoría nativa de MongoDB Enterprise/Atlas está documentada en la guía, pero no fue practicada en el laboratorio.

La aceptación formal de estos riesgos corresponde al responsable de seguridad o auditoría y al propietario de los datos. El DBA debe documentar las limitaciones técnicas y las medidas de control.

## 10. Índice de evidencias

| Archivo | Descripción | Hash |
|---|---|---|
| `01-calidad.md` | Revisión de calidad de datos | Pendiente |
| `02-responsables.md` | Matriz de responsables | Pendiente |
| `03-diccionario.md` | Diccionario de datos | Pendiente |
| `diccionario-clientes.csv` | Exportación del diccionario | Pendiente |
| `04-catalogo.md` | Catálogo de datos | Pendiente |
| `05-conservacion.md` | Criterios de conservación | Pendiente |
| `06-conciliacion.md` | Conciliación de cambios | Pendiente |
| `E1-configuracion-registro.txt` | Configuración de PostgreSQL | Pendiente |
| `E2-privilegios.txt` | Privilegios de usuarios | Pendiente |
| `E3-disparadores.txt` | Disparadores de auditoría | Pendiente |
| `E4-muestra-auditoria.txt` | Muestra de eventos de auditoría | Pendiente |
| `E5-bitacora-postgresql.log` | Bitácora exportada | Calcular SHA-256 |
| `E5-hash.txt` | Resultado del hash de la bitácora | Contiene el SHA-256 |
| `system-profile.json` | Operaciones registradas por MongoDB | Verificar existencia |
| `bitacora-mongod.log` | Bitácora de MongoDB | Verificar existencia |
| `hashes.sha256` | Hashes de evidencias de LAB-02 | Verificar existencia |

## Reflexión final
1. ¿Por qué el gobierno de datos no es “burocracia” en el contexto del problema inicial de la unidad?
Porque permite saber quién es responsable de la información, quién puede modificarla y cómo se deben proteger los datos. Ayuda a evitar errores, cambios no autorizados y pérdida de información.

2. ¿Qué diferencia hay entre el propietario técnico de una tabla en PostgreSQL y el propietario del dato?
El propietario técnico es el usuario que tiene control sobre la tabla dentro de PostgreSQL. El propietario del dato es el área o persona responsable de decidir cómo se utiliza, protege y conserva esa información.

3. ¿Por qué una política sin evidencia no supera una auditoría?
Porque no basta con decir que existe una política; también se debe demostrar que realmente se aplica. La evidencia permite comprobar que los procedimientos se cumplen.

4. ¿Qué parte del expediente sería la más difícil de mantener actualizada? ¿Cómo lo resolverías?
La parte más difícil sería el catálogo de datos y la matriz de responsables, porque los datos, usuarios y permisos pueden cambiar. Lo resolvería revisándolos periódicamente y actualizándolos cada vez que exista un cambio importante.

5. ¿Qué hallazgo de tu expediente tiene mayor impacto y por qué?
La desactivación del disparador de auditoría en PostgreSQL, porque permitió modificar el RFC de un cliente sin que el cambio quedara registrado en la tabla de auditoría. Esto afecta la confianza y la trazabilidad de la información.

6. ¿Por qué documentar una limitación es preferible a ocultarla ante una auditoría?
Porque permite conocer los riesgos reales del sistema y buscar soluciones. Ocultar una limitación puede generar una falsa impresión de seguridad y afectar la confianza en los resultados de la auditoría.

7. ¿Qué aprendiste al elaborar el expediente de auditoría?
Aprendí que no es suficiente con tener una base de datos funcionando; también es necesario controlar los accesos, registrar los cambios, conservar evidencias y definir responsables. Además, comprendí que cuando un evento no queda registrado, no siempre es posible demostrar después quién lo realizó.