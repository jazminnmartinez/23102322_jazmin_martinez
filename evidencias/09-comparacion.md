## Actividad 9 — Comparar los tres escenarios

| **Evento auditable** | **PostgreSQL (bitácora + disparador)** | **MongoDB Community (perfilador + bitácora)** | **MongoDB Enterprise/Atlas (auditoría nativa)** |
|---|---|---|---|
| Acceso exitoso | Si | Sí | Documentado, no practicado. |
| Acceso fallido | Sí | Sí | Documentado, no practicado. |
| Cambio de privilegios | Sí| No| Documentado, no practicado. |
| Cambio de estructura | Sí | Parcial, el perfilador registra operaciones, pero no ofrece una auditoría completa de estos cambios. | Documentado, no practicado. |
| Modificación de datos | Sí| Sí | Documentado, no practicado. |
| Valor anterior del dato | Sí | No | Documentado, no practicado. |
| Lectura de datos sensibles | Parcial: con log_statement = 'mod' no se registran los SELECT | Parcial, el nivel 2 registra consultas, pero el filtro de la Actividad 4 deja fuera las lecturas. | Documentado, no practicado. |
| Cambio de configuración del registro | Sí | Sí| Documentado, no practicado. |