# Laboratorio 8 · Respuestas · E018

## Parte B · C01 · La sesión bloqueadora

1. **En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?**
   Según `casos/20261210T065406Z_C01_diagnosticar.txt`, bloqueaba la sesión **SID `57`, SERIAL# `1609`** (`U8`, `ACTION = pantalla-ana`), que estaba en estado **`INACTIVE` desde hace `14 s`** tras ejecutar un `UPDATE` sobre `CUENTA` sin confirmar (`USED_UREC = 1`). Esperaban **3 sesiones** en estado `ACTIVE` (SID `61` durante `11 s`, SID `215` durante `13 s` y SID `216` durante `10 s`), todas detenidas en el evento **`enq: TX - row lock contention`**.

2. **¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?**
   Subir el aislamiento o reiniciar la instancia no resuelve un defecto de aplicación que deja transacciones abiertas tras una interacción de usuario (volvería a ocurrir y reiniciar tira todo el servicio). En `casos/20261210T065410Z_C01_solucionar.txt` se fijó **`MAX_IDLE_BLOCKER_TIME = 5`** (minutos), parámetro que hace que Oracle termine automáticamente y deshaga cualquier sesión inactiva que esté reteniendo bloqueos más allá de ese umbral.

## Parte B · C02 · El interbloqueo (ORA-00060)

1. **Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.**
   Según `casos/20261210T065433Z_C02_diagnosticar.txt` (`FREE_ora_2083.trc`):

   ```text
   Resource Name                             process session holds waits serial  process session holds waits serial
   TX-00020004-0000059B-CE1992F3-00000000          8      58     X        27134      32      18           X  14382
   TX-00080021-0000047F-CE1992F3-00000000         32      18     X        14382       8      58           X  27134
   ```

   La sesión **58** (`serial 27134`) retenía en modo exclusivo (`X`) la transacción `TX-00020004...` (cuenta `201`) mientras pedía en `X` la transacción de la **18** (`TX-00080021...`, cuenta `202`); simultáneamente, la sesión **18** (`serial 14382`) retenía `TX-00080021...` en `X` y esperaba en `X` a la **58**, cerrando el ciclo.

2. **¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?**
   Según `casos/20261210T065428Z_C02_provocar.txt` y `065440Z_C02_validar.txt`, Oracle abortó y deshizo **solo la sentencia** que detectó el ciclo (`ORA-00060` en la línea 5 de `L8_TRANSFERIR` de `L1`), manteniendo la sesión viva para que la aplicación decida si hacer `ROLLBACK` o reintentar. Bloquear las filas en un **orden canónico fijo (`FOR UPDATE ... ORDER BY id_cuenta`)** evita el interbloqueo porque garantiza que todas las transacciones adquieren los recursos en la misma secuencia, rompiendo la espera circular.

## Parte B · C03 · La clave ajena sin índice

1. **¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?**
   Según `casos/20261210T065454Z_C03_entender.txt` y `065457Z_C03_diagnosticar.txt`, la sesión `bajas` (SID `58`) estaba detenida en el evento **`enq: TX - row lock contention`**, solicitando **`REQUEST = S(4)`** sobre la transacción `TX` de la sesión `cafeteria` (SID `18`), mientras **`ROW_WAIT_OBJ#`** apuntaba a la tabla hija **`MOVIMIENTO`** debido a la clave ajena sin indexar `FK_MOV_CUENTA (ID_CUENTA)`.

2. **Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?**
   Según `casos/20261210T065502Z_C03_solucionar.txt` y `065510Z_C03_validar.txt`, **antes** del índice el `DELETE` se quedaba bloqueado indefinidamente (hasta matar las sesiones) al tener que validar toda la tabla `MOVIMIENTO`; **después** de crear `u8.ix_mov_cuenta`, terminó en **`00:00:00.00`** incluso con un `INSERT` abierto en paralelo. Se creó con **`ONLINE`** (`2,50 s`) para evitar bloquear las operaciones DML concurrentes sobre `MOVIMIENTO` durante su construcción.

## Parte B · C04 · La actualización perdida

1. **Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.**
   Según `casos/20261210T065521Z_C04_entender.txt` y `065523Z_C04_diagnosticar.txt`, con tres ingresos de `+100` sobre `1000`, el saldo **esperado era `1300`**, pero el **obtenido fue `1100`** (`ORA_ROWSCN = 7112722`):

   ```text
   t=0,5s S1: SELECT saldo -> 1000
   t=0,9s S2: SELECT saldo -> 1000  (lee antes de que S1 escriba)
   t=1,4s S3: SELECT saldo -> 1000  (lee antes de que S1/S2 escriban)
   t=1,5s S1: UPDATE saldo = 1000 + 100 -> 1100 (COMMIT)
   t=2,0s S2: UPDATE saldo = 1000 + 100 -> 1100 (sobrescribe S1)
   t=2,5s S3: UPDATE saldo = 1000 + 100 -> 1100 (sobrescribe S2)
   ```

2. **Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.**

   * **`SELECT ... FOR UPDATE` (`065527Z_C04_validar.txt`):** Ganas coherencia estricta en lógica compleja antes de escribir; pierdes concurrencia porque serializa las sesiones (`2 s` en total).

   * **`UPDATE saldo = saldo + p_importe` (atómico):** Ganas máxima simplicidad y mínimo tiempo de bloqueo de fila sin lecturas previas; pierdes la capacidad de validar condiciones de negocio complejas en PL/SQL antes de modificar.

   * **Control optimista con versión (`ORA_ROWSCN` o columna versión):** Ganas evitar bloqueos durante esperas de usuario; pierdes simplicidad en el código porque exige capturar conflictos de versión (`0 rows updated`) y reintentar.

## Parte B · C09 · ORA-00054 y la cola de pagos

1. **¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?**
   Según `casos/20261210T065539Z_C09_entender.txt` y `065540Z_C09_diagnosticar.txt`, cuando `ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(12))` falló al instante (`0,3 s`) con `ORA-00054`, la tabla estaba retenida en `V$LOCKED_OBJECT` por la **SID `18`** (`MODULE = L8-C09`, `ACTION = cobros`, `INACTIVE` desde hacía `5 s`) en modo **`RX(3)`** (*Row Exclusive*), y **`DDL_LOCK_TIMEOUT` valía `0`**.

2. **¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?**
   Según `casos/20261210T065548Z_C09_solucionar.txt`, con `FOR UPDATE SKIP LOCKED` el segundo cobrador capturó los pagos **`3, 4, 5 y 6`** (saltándose el `1` y el `2` bloqueados), y con `ddl_lock_timeout = 60` el `ALTER TABLE` esperó **`5,23 s`** hasta completar el cambio. **`NOWAIT`** falla al instante (`ORA-00054`) si hay bloqueo; **`WAIT n`** espera hasta `n` segundos antes de fallar; y **`SKIP LOCKED`** ignora las filas bloqueadas devolviendo solo las libres.

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. **Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?**
   Según `casos/20261210T065309Z_C13_entender.txt`, `065325Z` y `065329Z`:

   * **Antes (fallo por `ORA-02290` en la comisión):** **`501 = 1000, 502 = 1000, 503 = 0`** (el `ROLLBACK` completo deshizo todo).

   * **Después (con `SAVEPOINT antes_comision`):** **`501 = 900, 502 = 1100, 503 = 0`** (más `1` registro en `PAGO_PENDIENTE` por `2 €`).

   `ROLLBACK TO SAVEPOINT` deshace únicamente los cambios y bloqueos posteriores al punto de guardado, conserva los anteriores (`501 = 900`) y **deja la transacción abierta (`LOCAL_TRANSACTION_ID = 4.14.1003`)** porque no emite ni `COMMIT` ni `ROLLBACK` global.

2. **¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?**
   En `casos/20261210T065325Z_C13_diagnosticar.txt`, `ROLLBACK TO` liberó la fila `502`, pero como S1 (`SID 57`) seguía con la transacción abierta (`TX` activa), S2 (`SID 221`) permaneció en cola sobre esa `TX` hasta que S1 hiciera `COMMIT/ROLLBACK`, mientras que S3 (nueva petición) pudo tomar la fila libre al instante. S1 tenía la tabla en **`TM RX(3)`**: `SHARE` es incompatible con `RX(3)` y lanzó `ORA-00054`, mientras que `ROW SHARE` (`RS(2)`) es compatible con `RX(3)` y tuvo éxito.

## Parte B · C14 · Lectura consistente del cuadre

1. **DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?**
   Según `casos/20261210T065557Z_C14_entender.txt`, `065602Z` y `065608Z`:

   * **`READ COMMITTED`:** **`DIFERENCIA = 500`**.

   * **`SERIALIZABLE`:** **`DIFERENCIA = 0`**.

   * **`READ ONLY`:** **`DIFERENCIA = 0`** (cuenta 1 queda en `1500` tras el ingreso concurrente).

   En `READ COMMITTED` cada sentencia usa el SCN del instante en que empieza, por lo que entre la primera y la segunda consulta se cuela el `COMMIT` de `+500`; en `SERIALIZABLE` y `READ ONLY` todas las consultas de la transacción leen contra el mismo SCN de inicio.

2. **¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?**
   Según `casos/20261210T065602Z_C14_diagnosticar.txt`, el `UPDATE` falló con **`ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`**. Mantener abierta una transacción `READ ONLY` fija un SCN antiguo durante mucho tiempo: obliga a reconstruir bloques a partir del undo y, si los cambios concurrentes sobrescriben ese undo antes de terminar, provoca un **`ORA-01555: snapshot too old`**.

## Parte C · C05 · ORA-01555

1. **Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V\$UNDOSTAT?**
   Según `casos/20261210T070500Z_C05_provocar.txt`, `070521Z` y `070522Z`, `UNDO_L8` medía **`10 MB`**, con **`AUTOEXTENSIBLE = NO`** y **`UNDO_RETENTION = 900 s`**, y el informe falló a los **`20,31 s`** con `ORA-01555` (`_SYSSMU20_3068257255$`). En `V$UNDOSTAT` (franja `06:56–07:05`), **`SSOLDERRCNT = 1`** confirma la ocurrencia del error `ORA-01555`, mientras que **`MAXQUERYLEN = 0`** porque el intervalo de 10 minutos aún estaba abierto al tomar la foto (`TUNED_UNDORETENTION = 900`, `UNDOBLKS = 6610`).

2. **¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?**
   El error lo **sufre la consulta larga de lectura** (el informe), pero lo **provocan las transacciones concurrentes de escritura** (los `200` lotes con `COMMIT` cada `1000` filas en `11,49 s`) que reutilizan y sobrescriben los bloques de undo necesarios para reconstruir la imagen consistente. **`RETENTION GUARANTEE`** no es gratis porque impide reutilizar undo `UNEXPIRED` aunque falte espacio: si el tablespace se llena, hace fallar las transacciones DML activas con **`ORA-30036`**.

## Parte C · C06 · ORA-30036

1. **Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.**
   Según `casos/20261210T070601Z_C06_entender.txt`, `070602Z` y `070625Z`, cuando falló en `4,28 s` con `ORA-30036`, el tablespace `UNDO_L8` tenía solo **`10 MB`** (`AUTOEXTENSIBLE = NO`, `8,4 MB` `UNEXPIRED`), mientras que tras ampliarlo la actualización completa de las `200 000` filas requirió **`USED_UBLK = 5651` bloques**, equivalentes a **`44,1 MB`** de undo activo simultáneo (más de cuatro veces su tamaño inicial).

2. **¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?**
   Al partir la carga en lotes con `COMMIT` intermedios **se pierde la atomicidad global ("todo o nada")**: si el proceso falla a mitad, la tabla queda parcialmente actualizada y exige lógica de reanudación o compensación (además de aumentar el riesgo de `ORA-01555` para lectores concurrentes). Solo es aceptable en procesos idempotentes o cargas por lotes diseñadas para reintentarse por rangos sin comprometer la integridad transaccional.

## Parte C · C12 · Recuperación de la instancia

1. **¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.**
   Según `casos/20261210T070648Z_C12_provocar.txt`, `070659Z` y `070701Z`, tras el `SHUTDOWN ABORT` y rearanque, la **cuenta 1 mantuvo `1111`** porque había hecho `COMMIT` (su redo estaba en disco), mientras que la **cuenta 2 volvió a `1000`** porque su `2222` no estaba confirmado y se deshizo. Líneas del *alert log* (`070659Z_C12_solucionar.txt`):

   ```text
   07:06:54 Started redo application at
   07:06:54 Completed redo application of 63.43MB
   07:06:55 Completed crash recovery at
   ```

2. **¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?**
   Durante el *Crash Recovery*, el ***roll forward*** **(redo)** reaplica desde los *online redo logs* todos los cambios ocurridos desde el último checkpoint hasta el corte (`63,43 MB`), reconstruyendo tanto las transacciones confirmadas como las no confirmadas (incluido el undo); después, el ***rollback*** **(undo)** deshace las transacciones que quedaron sin `COMMIT` (como la cuenta 2). No hizo falta restaurar copias porque los *datafiles*, *control files* y *online redo logs* estaban intactos en disco.

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. **SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?**
   Según `casos/20261210T070720Z_C15_provocar.txt`, `070722Z`, `070725Z` y `070727Z`, el SCN anotado fue **`8126207`**, con **`20` movimientos** antes del `DELETE`, **`0`** después y **`20` filas recuperadas** mediante `INSERT ... SELECT ... AS OF SCN 8126207`. Se podían recuperar mientras los bloques de undo del borrado no fueran sobrescritos: como mínimo durante **`UNDO_RETENTION = 900 s` (`15 min`)**, aunque sin garantía estricta al estar en modo `NOGUARANTEE` (después devolvería `ORA-01555`).

2. **Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?**
   Según `casos/20261210T070725Z_C15_diagnosticar.txt`, al insertar `20 000` filas en `L8_TMP`, el redo generado bajó de **`124 776 bytes`** (`TEMP_UNDO_ENABLED = FALSE`) a solo **`280 bytes`** (`TEMP_UNDO_ENABLED = TRUE`, al desviar el undo al tablespace temporal). Al conmutar `UNDO_TABLESPACE` a `UNDO_L8B`, los `10` segmentos del antiguo `UNDOTBS1` pasaron directamente a **`OFFLINE`** (sin `PENDING OFFLINE` porque no había transacciones abiertas) y los `10` de `UNDO_L8B` quedaron **`ONLINE`**.

## Parte D · Incidente 1 · INC-807

* **Síntoma (con números):** El script de mantenimiento `/tmp/t8/mantenimiento_807.sql` **falla al instante** con **`ORA-00054`** al intentar ampliar `U8.PAGO_PENDIENTE.ESTADO` de **`10` a `15` caracteres (`VARCHAR2(15)`)**, existiendo `1` sesión bloqueando la tabla (`incidentes/071249Z_INC-807_verificar.txt` y `071311Z_INC-807_diagnostico.txt`).

* **Pasos del PB-8 seguidos (herramientas y vistas):** Playbook PB-8 ruta C y luego A. Inspección con `t8 locks PAGO_PENDIENTE` y `t8 bloqueos` (vacío porque el DDL falla sin esperar), comprobación de `ddl_lock_timeout = 0`, consulta a `V$LOCKED_OBJECT`, `V$SESSION` y `V$TRANSACTION` (`incidentes/071311Z_INC-807_diagnostico.txt`), prueba de espera con `ddl_lock_timeout = 60` (`071324Z_INC-807_arreglo1.txt`) y cierre de sesión con `t8 matar 58`.

* **Causa raíz:** La sesión **SID `58`, SERIAL# `6437`** (`U8`, `MODULE = INC-807`, `ACTION = cobro`) dejó una transacción abierta (`UPDATE pago_pendiente SET estado = 'COBRANDO'`, `USED_UREC = 1`) en estado **`INACTIVE` desde las `07:12:47`** (`25 s` en diagnóstico y `93 s` tras esperar), reteniendo `TM RX(3)` sobre el objeto `75726` (`PAGO_PENDIENTE`) mientras `ddl_lock_timeout` estaba a `0`.

* **Arreglo aplicado (órdenes exactas) y por qué ese:** Primero se probó esperar con `ALTER SESSION SET ddl_lock_timeout = 60;`, pero volvió a fallar tras `00:01:00.06` (`071324Z_INC-807_arreglo1.txt`), confirmando un cobro abandonado. Se terminó la sesión bloqueadora con `ALTER SYSTEM KILL SESSION '58,6437' IMMEDIATE;` (`t8 matar 58`, deshaciendo el cobro inconcluso) y se añadió `ALTER SESSION SET ddl_lock_timeout = 60;` al inicio de `/tmp/t8/mantenimiento_807.sql` antes de `ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(15));` (`071442Z_INC-807_mantenimiento.txt`), completando el DDL en **`0,12 s`**. Adicionalmente, tras quedar invalidado el procedimiento `U8.L8_PAGAR` por un `ALTER TABLE` sobre `PAGO_PENDIENTE` (el de C09 o el de INC-807), se recompiló explícitamente mediante `ALTER PROCEDURE u8.l8_pagar COMPILE;` (`incidentes/20261210T073634Z_INC-807_recompilar.txt`).

* **Verificación (archivo de evidencia con todo OK):** En `incidentes/071444Z_INC-807_verificar.txt` (3 OK): `ESTADO` tiene longitud **`15` (`VARCHAR2(15)`)** y hay **`0` sesiones** reteniendo bloqueos sobre `PAGO_PENDIENTE`. La validez de `U8.L8_PAGAR` se comprueba en `incidentes/20261210T073634Z_INC-807_recompilar.txt` (`No errors`) y en `09-verificacion-final.txt` (`objetos inválidos en U8 (0)`).

* **Prevención (qué evitaría que se repita) y qué precio aceptas:** Incluir `DDL_LOCK_TIMEOUT` en los scripts de mantenimiento y recompilar explícitamente los objetos PL/SQL dependientes comprobando `DBA_OBJECTS` tras cualquier cambio de esquema (aceptando el precio de que el script tarde más en ventanas con tráfico), junto con activar **`MAX_IDLE_BLOCKER_TIME`** en la PDB para cortar automáticamente transacciones ociosas que bloqueen recursos (aceptando el precio de que esas sesiones abandonadas sufran `ROLLBACK`).

## Parte D · Incidente 2 · INC-804

* **Síntoma (con números):** El informe de cierre (que tarda hasta **`38 minutos` / `2280 s`**) falla a los **`19,4 s`** tras leer `1` fila con **`ORA-01555: snapshot too old: rollback segment number 16 with name "_SYSSMU16_771473761$" too small`**, con `UNDO_RETENTION = 300 s` y un tablespace de undo no autoextensible (`incidentes/071511Z_INC-804_verificar.txt`).

* **Pasos del PB-8 seguidos (herramientas y vistas):** Playbook PB-8 ruta E. Revisión con `t8 undo` y `t8 parametros`, análisis de `DBA_TABLESPACES` / `DBA_DATA_FILES`, `DBA_UNDO_EXTENTS`, `V$UNDOSTAT` y el *alert log* (`incidentes/071534Z_INC-804_diagnostico.txt`).

* **Causa raíz:** El tablespace activo **`UNDO_L8`** había sido reducido a **`10 MB` fijos (`AUTOEXTENSIBLE = NO`, `NOGUARANTEE`)** y **`UNDO_RETENTION` estaba en `300 s`** (`TUNED_UNDORETENTION = 70 s` en `V$UNDOSTAT`, `9 MB` `UNEXPIRED`, `SSOLDERRCNT = 1`). Con `10 MB` sin crecimiento, las escrituras concurrentes sobrescribían el undo necesario para la lectura consistente del informe.

* **Arreglo aplicado (órdenes exactas) y por qué ese:** En `incidentes/071534Z_INC-804_arreglo.txt` se redimensionó el datafile de `UNDO_L8`, se activó su autoextensión y se elevó la retención por encima de los `38 minutos` del informe (`2700 s` = `45 min`), ya que en modo `NOGUARANTEE` una retención alta sin espacio disponible no surte efecto:

  ```sql
  ALTER DATABASE DATAFILE '<fichero de UNDO_L8>' RESIZE 200M;
  ALTER DATABASE DATAFILE '<fichero de UNDO_L8>' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;
  ALTER SYSTEM SET undo_retention = 2700;
  ```

* **Verificación (archivo de evidencia con todo OK):** En `incidentes/071558Z_INC-804_verificar.txt` (4 OK): el informe completa las **`200 000` filas leídas** en `20,1 s` con carga concurrente, **`UNDO_RETENTION = 2700 s`** y el undo queda **`AUTOEXTENSIBLE` (`200 MB`, máx. `2048 MB`)**.

* **Prevención (qué evitaría que se repita) y qué precio aceptas:** Dimensionar `UNDO_RETENTION` por encima de la consulta más larga observada en `V$UNDOSTAT` (`MAXQUERYLEN`) y mantener `AUTOEXTEND ON` con límite máximo controlado, vigilando `SSOLDERRCNT`. El precio aceptado es un mayor consumo de espacio en disco para retener el historial de undo (evitando activar `RETENTION GUARANTEE`, cuyo precio sería provocar `ORA-30036` en las cargas).

## Parte E · Reflexión

1. **De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?**
   El **C01 (sesión bloqueadora inactiva)** y el **C04 (actualización perdida)** son los más habituales en aplicaciones web reales: formularios que abren transacción al cargar una ficha sin confirmar (`C01`) o procesos concurrentes de saldo/stock que leen sin `SELECT ... FOR UPDATE` ni actualización atómica (`C04`). Ahora protegería toda lectura previa a modificación con `FOR UPDATE` (o `UPDATE` atómico) y configuraría `MAX_IDLE_BLOCKER_TIME` para que ninguna sesión abandonada bloquee indefinidamente al resto.

2. **Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).**
   En esta sesión completé y validé los once casos evaluables obligatorios (★: C01, C02, C03, C04, C05, C06, C09, C12, C13, C14 y C15) junto con los dos incidentes asignados (`INC-807` e `INC-804`), por lo que no dispongo de evidencias registradas de los casos opcionales sin ★ (`C07`, `C08`, `C10` o `C11`).