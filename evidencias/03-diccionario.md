### Actividad 3 — Diccionario de datos operativo dentro del motor

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
|---|---|---|---|---|---|
| rfc | Dato personal | Facturación | Vista enmascarada para soporte | Sí, LAB-01 Parte B | Debe tener un formato de RFC válido |
| correo | Dato personal | Enviar notificaciones y contactar al cliente | Acceso restringido y validación del formato | Sí, LAB-01 Parte B | Debe tener un correo válido y no repetirse |
| nombre | Dato personal identificador directo | Identificar al cliente | Acceso restringido | Sí, LAB-01 Parte B | No debe estar vacío |
| telefono | Dato personal | Contactar al cliente | Acceso restringido | Sí, LAB-01 Parte B | Debe contener un número telefónico válido |
| edad | Dato personal | Analizar información de los clientes | Uso de datos para análisis general | Sí, LAB-01 Parte B | Debe ser una edad válida y no negativa |
| ciudad | Dato personal indirecto | Conocer la ubicación del cliente | Acceso restringido | Sí, LAB-01 Parte B | No debe contener datos incorrectos |
| codigo_postal | Dato personal indirecto | Ubicación y envío de información | Acceso restringido | Sí, LAB-01 Parte B | Debe tener un código postal válido |
| fecha_alta | Dato relacionado con el cliente | Conocer cuándo se registró el cliente | Acceso restringido | Sí, LAB-01 Parte B | Debe ser una fecha válida |

#### 1. ¿Qué ventaja tiene guardar el significado en COMMENT en lugar de solo en un documento aparte?
La ventaja es que la información queda guardada directamente en PostgreSQL, junto con la tabla y sus columnas. Así, cualquier persona que consulte la base de datos puede conocer para qué sirve cada dato sin tener que buscar otro documento. También ayuda a mantener la información organizada y actualizada.

#### 2. ¿Quedaron registrados los COMMENT en la bitácora? ¿Con qué nivel de log_statement?
Los comandos COMMENT son operaciones de definición de datos, por lo que se registran en los logs de PostgreSQL cuando log_statement está configurado como ddl, mod o all.

#### 3. ¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?
La información que debe mantenerse fuera de PostgreSQL es aquella que contiene detalles internos de la empresa, como quién es responsable de cada dato, quién puede consultarlo, las autorizaciones, las reglas del negocio y los procedimientos para corregir errores.
