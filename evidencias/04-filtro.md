## Actividad 4 — Reducir el volumen con un filtro

### 1. ¿Qué perdiste de evidencia al aplicar el filtro? ¿Qué ganaste?
Perdí el registro de las consultas normales, porque el filtro ahora solo guarda las operaciones que modifican datos, como insertar, actualizar o eliminar y gané que se guarda menos información y es más fácil revisar los cambios importantes sin tener tantos registros innecesarios.

### 2. ¿Qué filtro usarías si solo interesaran operaciones sobre la colección clientes?
Usaría un filtro por el campo ns, que identifica la base de datos y la colección, sería comercial.clientes.
db.setProfilingLevel(1, {
  filter: { ns: "comercial.clientes" }
})