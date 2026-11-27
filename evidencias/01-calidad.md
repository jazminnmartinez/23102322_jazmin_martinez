### Actividad 1 — Calidad de datos desde la operación

| # | Hallazgo | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
|---|---|---|---|---|---|
| C1 | Posible cliente duplicado | 1 y 7 | Unicidad del correo | Área comercial o responsable de clientes | Verificar si ambos registros pertenecen a la misma persona antes de fusionarlos. |
| C2 | RFC incompleto o inválido | 7 y 8 | Validez y completitud del RFC | Cliente y área administrativa o fiscal | Solicitar y verificar el RFC correcto. |
| C3 | Correo con formato inválido | 8 | Validez del correo electrónico | Área comercial o responsable de clientes | Solicitar un correo electrónico válido a Jorge. |
| C4 | Edad fuera de rango | 8 | Validez y rango permitido | Área comercial o responsable del dato | Verificar la edad correcta con la fuente correspondiente. |

##### 1. ¿Por qué el DBA no debe corregir por su cuenta el RFC del registro 7?
Porque el DBA no sabe cuál es el RFC verdadero de Ana. No puede inventar ni cambiar ese dato sin consultar primero con ella o con el área encargada de sus datos. Su trabajo es cuidar la base de datos, no decidir qué información personal es correcta.
#### 2. ¿Qué restricción (CHECK, UNIQUE) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?
- C1: Una restricción UNIQUE para evitar que dos clientes tengan el mismo correo.
- C2: Una restricción CHECK para revisar que el RFC tenga el formato correcto y que no esté vacío si es obligatorio.
- C3: Una restricción CHECK para evitar que se registren correos con un formato incorrecto.
- C4: Una restricción CHECK para evitar edades menores de 18 o mayores de 120 años.

#### 3. Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?
El mecanismo que dejará evidencia es el trigger de auditoría que hicimos en el LAB-01. Este guarda información sobre los cambios realizados, como quién hizo la modificación, cuándo la hizo y cuáles eran los datos anteriores y cuáles son los nuevos. Así se puede saber qué pasó con la información de cada cliente.