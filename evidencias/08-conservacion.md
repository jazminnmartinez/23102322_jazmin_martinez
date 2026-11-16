## Actividad 8 — Conservación: exportar antes de perder

### 1. Menciona tres formas en que la evidencia del perfilador o de la bitácora puede perderse sin que nadie la borre deliberadamente.
Al reiniciar MongoDB, los eventos que estaban guardados en la memoria de getLog se pierden, si system.profile llega a su límite de espacio y si no se exportan los archivos a tiempo.
### 2. ¿Por qué el tamaño de 1 MB de system.profile es un problema de conservación y no solo de espacio?
Porque se tiene una capacidad limitada para guardar los registros, cuando se llena, los documentos más antiguos pueden ser reemplazados por nuevos, haciendo que se pierda información que podría servir para investigar algún problema.

### 3. ¿Por qué getLog sirve para interpretar pero no para conservar?
Porque getLog permite consultar los eventos recientes y revisar qué ocurrió en el servidor, pero los guarda temporalmente en memoria, cuando MongoDB se reinicia, esa información se pierde. 