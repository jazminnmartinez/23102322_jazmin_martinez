### Actividad 4 — Catálogo mínimo de datos

| ID | Conjunto de datos | Motor | Ubicación | Propietario | Custodio | Clasificación | Contiene datos personales | Finalidad | Conservación | Diccionario |
|---|---|---|---|---|---|---|---|---|---|---|
| CAT-01 | Clientes | PostgreSQL 16 | Servidor PostgreSQL / comercial / public.clientes | Gerencia Comercial | DBA | Confidencial | Sí | Guardar y consultar la información de los clientes | Mientras el cliente mantenga una relación comercial y según las políticas de la empresa | diccionario-clientes.csv |
| CAT-02 | Auditoría de clientes | PostgreSQL 16 | Servidor PostgreSQL / comercial / auditoria.cambios_clientes | Gerencia Comercial y responsable de auditoría | DBA | Confidencial | Sí | Registrar los cambios realizados a los datos de los clientes | Según las políticas de auditoría de la empresa | Diccionario de auditoría |
| CAT-03 | Registro de cambios | PostgreSQL 16 | Servidor PostgreSQL / comercial / gobierno.solicitudes_cambio | Gerencia Comercial | DBA | Confidencial | Puede contener | Registrar las solicitudes de modificación de datos | Según las políticas de la empresa | Pendiente de Actividad 7 |
| CAT-04 | Clientes (tienda) | MongoDB 7 | Servidor MongoDB / comercial / clientes | Gerencia Comercial | Administrador de MongoDB | Confidencial | Sí | Almacenar información de clientes utilizada por la tienda | Mientras exista una relación comercial y según las políticas de la empresa | Diccionario de MongoDB |
| CAT-05 | Perfilado | MongoDB 7 | Servidor MongoDB / comercial / system.profile | Responsable de seguridad | Administrador de MongoDB | Confidencial | Sí, puede contener | Registrar información sobre las operaciones realizadas en MongoDB | Según las políticas de seguridad de la empresa | Diccionario de MongoDB |

#### 1. ¿Por qué CAT-02 y CAT-05 contienen datos personales aunque su propósito sea la auditoría?
Porque aunque estas tablas se utilizan para revisar cambios y movimientos, pueden guardar información relacionada con los clientes, como sus nombres, correos o datos que fueron modificados. Por eso también deben protegerse y tener acceso limitado.

#### 2. ¿Qué pasa si CAT-01 y CAT-04 tienen propietarios distintos y el RFC de un cliente difiere entre ambos motores?
Puede haber confusión sobre cuál RFC es el correcto. También podrían generarse errores al facturar o consultar la información del cliente. Por eso es importante que exista un responsable que revise y autorice las correcciones para mantener los datos iguales en ambos sistemas.

#### 3. ¿Qué información del catálogo cambia con más frecuencia y quién debe actualizarla?
La información que puede cambiar más seguido es el custodio, la ubicación de los datos, los responsables y las reglas de conservación. El DBA o administrador debe actualizar la parte técnica, mientras que el propietario de los datos debe revisar y actualizar la información relacionada con su uso y responsabilidad.