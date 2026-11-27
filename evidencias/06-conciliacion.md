### Actividad 7 — Registro de cambios y conciliación

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
|---|---|---|---|---|---|
| 2026-10-25 22:54:26.533 | postgres | ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20) | CAM-2026-014 | Sí | El cambio tiene una solicitud aprobada y se realizó dentro de la ventana autorizada |
| 2026-10-25 22:50:53.549 | postgres | ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes | No identificado | No | Se desactivó el disparador de auditoría sin una solicitud de cambio identificada |
| 2026-10-25 22:50:09.367 | postgres | GRANT UPDATE ON clientes TO app_ventas | No identificado | No identificado | Se debe comprobar si existe una solicitud que autorice este cambio de permisos |

#### 1. ¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?
Los cambios que aparecen sin un folio relacionado son los siguientes:
- REVOKE UPDATE ON clientes FROM soporte_ana: parece parte de la preparación de permisos del laboratorio. Se debe comprobar que haya sido solicitado.
- GRANT UPDATE ON clientes TO app_ventas: también puede ser parte de la preparación, pero debe tener una autorización.
- ALTER TABLE clientes ADD COLUMN segmento VARCHAR(20): parece un cambio de estructura realizado durante el laboratorio.
- CREATE ROLE rol_temporal LOGIN: parece una cuenta creada para las prácticas. Debe revisarse que no permanezca habilitada sin necesidad.
- ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes: representa un hallazgo importante porque se desactivó el registro automático de cambios.
- ALTER TABLE clientes ENABLE TRIGGER trg_auditoria_clientes: vuelve a activar el disparador, pero no elimina el riesgo del tiempo durante el que estuvo desactivado.

#### 2. La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea 163 de la 169?
Es un hallazgo grave porque al desactivar el disparador se pueden realizar modificaciones en los clientes sin que se guarden automáticamente en la tabla de auditoría. La diferencia es que la línea 163 muestra que el usuario app_ventas intentó desactivar el disparador, mientras que la línea 169 muestra que el usuario postgres también ejecutó esa acción. Esto permite identificar qué usuarios participaron en la operación.

#### 3. ¿Qué limitación tiene esta conciliación si log_statement estuvo en none durante algún periodo?
La limitación es que durante ese periodo PostgreSQL no registró las sentencias SQL en la bitácora. Por eso, podrían existir cambios que no aparecen en los registros y no sería posible comprobar completamente quién los realizó o cuándo ocurrieron. La falta de registros no significa que no hayan existido cambios.

#### 4. ¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?
Lo ideal es que la conciliación la realice otra persona, como el responsable de auditoría o seguridad. Así se puede revisar el trabajo del DBA de manera independiente y evitar que una misma persona realice los cambios y sea quien los apruebe o revise.