## Actividad 2 — El incidente sin perfilado

### 1. ¿Puedes demostrar qué cambió? ¿Y quién se conectó a esa hora?
No puedo demostrar exactamente qué dato cambió usando los registros, porque el perfilador estaba apagado y la bitácora tampoco guardó el cambio del RFC, la aplicación app-ventas-web se conectó y se autenticó correctamente a esa hora y el resultado de updateOne indica que se modificó un registro, pero no queda guardado en la evidencia qué valor tenía antes ni cuál quedó después.

### 2. ¿Por qué mongosh abre varias conexiones (conn8, conn9, …) para una sola instrucción? ¿Cuál es la que se autentica?
Porque mongosh puede abrir más de una conexión para comunicarse con MongoDB y realizar distintas tareas, aunque ejecutemos una sola instrucción. En este caso, cada conexión aparece con un identificador diferente, como conn8 o conn9. La que se autentica es la que muestra el mensaje Successfully authenticated; en el resultado de la bitácora se observa que fue conn9.