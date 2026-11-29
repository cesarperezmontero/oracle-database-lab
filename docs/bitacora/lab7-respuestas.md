# Laboratorio 7 · Respuestas · E018

## Parte B · C01 · Más sesiones no es más rendimiento
1. **¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?**
   Según `casos/20261129T135734Z_C01_entender.txt` y `casos/20261129T135818Z_C01_validar.txt`, con **1 sesión** se obtuvieron **4,1 llamadas/s** y **p95 = 252,3 ms**; con **2 sesiones**, **7,7 llamadas/s** y **p95 = 288 ms**; y con **8 sesiones**, **7,3 llamadas/s** y **p95 = 1490,6 ms**. Recomiendo un pool de **2 sesiones** porque iguala a `CPU_COUNT = 2` (`135735Z_C01_diagnosticar.txt`), obteniendo el máximo caudal posible con una latencia p95 más de 5 veces menor que con 8 sesiones al evitar colas de CPU.

2. **¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?**
   Según `casos/20261129T135735Z_C01_diagnosticar.txt`, con 8 sesiones (`AAS = 7,8`, `234` de `323` muestras esperando) domina el evento **`resmgr:cpu quantum` con un 72,4 %** (frente al `27,6 %` en `ON CPU`). En Oracle Free significa que las sesiones esperan turno de procesador porque el gestor de recursos (*Resource Manager*) limita la instancia a 2 CPU (`CPU_COUNT = 2`).

3. **Comprueba la ley de Little (N = X · R) con tus tres medidas.**
   Según `casos/20261129T135819Z_C01_observar.txt`, multiplicando el caudal ($X$) por el tiempo medio de respuesta en segundos ($R$):
   - **N1 (1 sesión):** $4,1\text{ /s} \cdot 0,2353\text{ s} \approx \mathbf{1,0}$
   - **N2 (2 sesiones):** $7,7\text{ /s} \cdot 0,2564\text{ s} \approx \mathbf{2,0}$
   - **N8 (8 sesiones):** $7,3\text{ /s} \cdot 1,0694\text{ s} \approx \mathbf{7,8}$

## Parte C · C03 · Literales y análisis completos
1. **Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).**
   Según `casos/20261129T140043Z_C03_diagnosticar.txt`, `140045Z` y `140048Z` (para 5000 fichas):
   - **Literales (`LITERAL`):** **5033 hard parses** y **4860 ms** en total (`0,972 ms` por ficha; `84 %` del tiempo analizando).
   - **Variables de enlace (`BIND`):** **22 hard parses** y **280 ms** en total (`0,056 ms` por ficha; 1 único cursor).
   - **`CURSOR_SHARING = FORCE`:** **22 hard parses** y **480 ms** en total (`0,096 ms` por ficha).

2. **¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V\$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?**
   Según `casos/20261129T140043Z_C03_diagnosticar.txt` y `140048Z`, `FORCE` es solo un paliativo porque sigue costando casi el doble que las variables de enlace (`480 ms` frente a `280 ms`), sustituye todos los literales (incluidos los necesarios para histogramas) y oculta el defecto del código. En `V$SQL` lo delata que una misma **`FORCE_MATCHING_SIGNATURE` (`14573098645096361820`)** agrupa **5000 `SQL_ID` distintos** (con literales) o aparece el texto reescrito con `:"SYS_B_0"` (`SQL_ID bba34k3qhx6j7`).

## Parte C · C04 · El informe que se desborda a TEMP
1. **Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?**
   Según `casos/20261129T140102Z_C04_entender.txt`, `140103Z` y `140106Z`:
   - **Antes (`LEGADO`, `MANUAL`):** **5456 bloques de TEMP** (`42,6 MB`), pasada **`1 PASS`** (necesitaba `48 MB` y solo tenía `1016 KB`) y **4300 ms**.
   - **Después (`AUTO_COMPLETO`, `AUTO`):** **0 bloques de TEMP**, pasada **`OPTIMAL`** (`63,7 MB` en PGA) y **1190 ms**.
   El disparador **`T6.C04_LEGADO`** (`AFTER LOGON`) ejecutaba `ALTER SESSION SET workarea_size_policy = MANUAL` y `sort_area_size = 1048576` (`1 MB`), impidiendo usar la PGA automática (`global memory bound = 100 MB`).

2. **¿Por qué el TOP 100 cabe en memoria y el informe completo no?**
   Según `casos/20261129T140107Z_C04_validar.txt` y `140108Z` (`AUTO_TOP100`: `130 ms`, `0` bloques TEMP, `OPTIMAL`), el `TOP 100` aplica una ordenación **`SORT ORDER BY STOPKEY`**: Oracle solo conserva en memoria las 100 mejores filas mientras lee los datos, sin tener que ordenar simultáneamente el millón completo de registros.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. **Copia el predicado que delata el problema en el plan real y explica de dónde sale.**
   Según `casos/20261129T144036Z_C07_diagnosticar.txt` (`SQL_ID 0dbx7196jdajy`, plan `2571571058`), el predicado es:
   `2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`
   Sale de una conversión implícita: la columna `CODIGO_POSTAL` es texto (`VARCHAR2`), pero la aplicación envía un parámetro numérico (`Peeked Binds: :B1 (NUMBER): 30038`), obligando a Oracle a aplicar `TO_NUMBER` sobre cada fila e inutilizando el índice `IX_T6_PED_CP`.

2. **Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?**
   Según `casos/20261129T144035Z_C07_entender.txt`, `144036Z` y `144039Z`, **V1** hacía **5227 lecturas** por búsqueda con **p95 = 94,9 ms** (`TABLE ACCESS FULL`), mientras que **V2** (pasando texto) hace **95 lecturas** con **p95 = 0,9 ms** (`INDEX RANGE SCAN`). `EXPLAIN PLAN` no lo vio (`plan hash 2982358210`) porque no ejecuta la sentencia ni inspecciona el tipo de dato real de la variable vinculada (*bind peeking*).

## Parte D · C08 · E-Rows frente a A-Rows
1. **Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?**
   Según `casos/20261129T144047Z_C08_diagnosticar.txt` y `144048Z` (para `Ciudad0042` y `COM09`):
   - **Antes del grupo de columnas (`SQL_ID ac0qt2316arau`):** estimación **E-Rows = 3** (`2,9`) frente a **A-Rows = 56** reales.
   - **Después del grupo de columnas (`SQL_ID bz87sqwh232tx`):** estimación **E-Rows = 50** frente a **A-Rows = 56** reales.
   Se separan por primera vez en la **línea Id = 3** (`TABLE ACCESS BY INDEX ROWID BATCHED CLIENTE` con `filter COMUNIDAD='COM09'`), arrastrando el error al resto del plan (`28` estimados frente a `599` pedidos reales).

2. **¿Por qué el optimizador multiplicaba mal las dos selectividades?**
   Según `casos/20261129T144045Z_C08_entender.txt` y `144051Z`, sin estadísticas extendidas el optimizador asume independencia entre columnas y multiplica ambas selectividades ($\frac{1}{2000} \times \frac{1}{17} \approx 2,9$ sobre $100\,000$). Sin embargo, la ciudad determina funcionalmente la comunidad, por lo que la selectividad real del par `(CIUDAD, COMUNIDAD)` es $\frac{1}{2000}$ (`NUM_DISTINCT = 2000`).

## Parte E · C12 · Estadísticas obsoletas
1. **Filas según las estadísticas y reales; método de unión y lecturas antes y después.**
   Según `casos/20261129T144354Z_C12_entender.txt`, `144356Z` y `144400Z`:
   - **Antes:** las estadísticas marcaban **100 filas** (`STALE = YES`) frente a **200 100 filas reales**; eligió **`NESTED LOOPS`** (`200K` iteraciones sobre `PK_T6_PEDIDO`), consumiendo **212 169 lecturas lógicas** (`274 ms`).
   - **Después:** tras recoger estadísticas (**200 100 filas**, `STALE = NO`), cambió a **`HASH JOIN`**, bajando a **5907 lecturas lógicas** (`0,19 s` y `0` bloques en `TEMP`).

2. **¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?**
   Según `casos/20261129T144401Z_C12_observar.txt`, la tarea automática (`auto optimizer stats collection`) solo corre dentro de sus ventanas nocturnas (`MONDAY_WINDOW` a las 22:00, `SUNDAY_WINDOW` a las 06:00). Si una carga termina de madrugada (p. ej. a las 03:00), las estadísticas quedan obsoletas hasta la noche siguiente; por eso **debe recogerlas el propio proceso de carga justo al finalizar**.

## Parte E · C13 · El ciclo de estadísticas con red
1. **Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.**
   Según `casos/20261129T144432Z_C13_solucionar.txt` y `144449Z`:
   - **Pendientes:** `SET_TABLE_PREFS(...,'PUBLISH','FALSE')` y `GATHER_TABLE_STATS` (`SIZE 254`); comprobado en **`DBA_TAB_PENDING_STATS`**.
   - **Probar:** `ALTER SESSION SET optimizer_use_pending_statistics = TRUE` y `EXPLAIN PLAN` (estima exacto `185 277`); comprobado en **`PLAN_TABLE`**.
   - **Publicar:** `PUBLISH_PENDING_STATS` y `PUBLISH = TRUE`; comprobado en **`DBA_TAB_STATISTICS`** (`STALE = NO`).
   - **Restaurar:** `RESTORE_TABLE_STATS` (retención de `31 días` en **`DBA_TAB_STATS_HISTORY`**); comprobado en **`DBA_TAB_COL_STATISTICS`** (histograma vuelve a `NONE`).
   - **Bloquear:** `LOCK_TABLE_STATS`; comprobado en **`DBA_TAB_STATISTICS`** (`STATTYPE_LOCKED = ALL`).

2. **¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?**
   Según `casos/20261129T144449Z_C13_observar.txt`, al recoger sobre estadísticas bloqueadas saltó **`ORA-20005: object statistics are locked (stattype = ALL)`**. Si realmente hace falta actualizarlas, se ejecuta `DBMS_STATS.GATHER_TABLE_STATS` con **`force => TRUE`** o se desbloquean antes con `DBMS_STATS.UNLOCK_TABLE_STATS`.

## Parte E · C14 · El índice invisible
1. **Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?**
   Según `casos/20261129T144453Z_C14_entender.txt`, `144500Z` y `144501Z`, el panel bajó de **5266 lecturas lógicas** (`22,4 ms`, `TABLE ACCESS FULL`) a **118 lecturas lógicas** (`0,44 ms`, `INDEX RANGE SCAN` de `IX_T6_C14_PEND`). Se creó **`INVISIBLE`** y se probó en privado en esa única sesión mediante **`ALTER SESSION SET optimizer_use_invisible_indexes = TRUE`** (`116 buffers`) antes de pasarlo a `VISIBLE`.

2. **Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?**
   Según `casos/20261129T144514Z_C14_observar.txt`, al modificar `20 000` pedidos se generaron **`9007 KB`** de redo sin índice, **`10 402 KB`** con el índice **`INVISIBLE`** y **`10 403 KB`** con el índice **`VISIBLE`**. Demuestra que un índice invisible tiene exactamente el mismo coste de mantenimiento en escritura (DML y redo, ~`1,4 MB` extra) que uno visible, aunque el optimizador no lo use.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. **SLI y SLO; p95 antes y después; instantáneas AWR que usaste.**
   Según `casos/20261129T145000Z_C17_entender.txt`, `145210Z` y `herramientas/20261129T145318Z_t6-awr.txt`:
   - **SLI y SLO:** el SLI es la p95 de la búsqueda por código postal (`T6.APP_LOG`) y el SLO es **p95 < 20 ms**.
   - **p95 antes y después:** bajó de **368,3 ms** (`2609` llamadas, incumpliendo) a **0,57 ms** (`34 096` llamadas, cumpliendo).
   - **Instantáneas AWR:** **84 → 85** para V1 (`14:47:53–14:49:57`) y **86 → 87** para V2 (`14:50:07–14:52:08`).

2. **¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?**
   Según `casos/20261129T145004Z_C17_diagnosticar.txt` y `145006Z`, **ASH** señaló el `SQL_ID 0dbx7196jdajy` en CPU (`247` muestras `ON CPU` y `45` en `resmgr:cpu quantum`); **AWR** midió su coste (`2603` ejecuciones, `292,2 s`, `5238 gets/ejecución`); y **ADDM** lo marcó como *Finding 1* (`90,62 %` del DB time). Ninguna decía la causa técnica (el desacuerdo de tipos `TO_NUMBER("CODIGO_POSTAL")=:B1` del plan real). El **ÚNICO cambio** fue desplegar `BUSCAR_CP_V2` (con parámetro `VARCHAR2` en vez de `NUMBER`).

## Parte F · C18 · SQL Plan Management
1. **PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.**
   Según `casos/20261129T145227Z_C18_entender.txt` y `145232Z` (`SQL_ID 8hn59jfgw00y7`):
   - **Lunes:** `PLAN_HASH_VALUE` = **`1767728868`**, **194 lecturas** por ejecución (`INDEX RANGE SCAN`).
   - **Martes:** `PLAN_HASH_VALUE` = **`2571571058`**, **5227 lecturas** por ejecución (`TABLE ACCESS FULL`).
   - **Con la línea base (`SQL_PLAN_0a27u7nan424ba00b9863`):** `PLAN_HASH_VALUE` = **`1767728868`**, **190 lecturas** por ejecución.

2. **¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?**
   Según `casos/20261129T145236Z_C18_observar.txt`, la tarea de evolución (`TASK_194`, `SPM EVOLVE`) **rechazó el plan nuevo** (`SQL_PLAN_0a27u7nan424b95a18d93`, dejándolo en `ACCEPTED = NO`) porque su rendimiento verificado fue `0.14668` veces peor que el plan base. Queda pendiente arreglar la preferencia de estadísticas de `PEDIDO` (`METHOD_OPT = FOR ALL COLUMNS SIZE 1`) o recoger un histograma en `ESTADO` para corregir la estimación de `250K` filas.

## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):** El informe de cestas abandonadas tarda desde la carga nocturna; `CESTA` tiene **168 100 filas reales** frente a **100 estimadas** (`incidentes/145522Z_INC-605_verificar.txt`) y la consulta ejecuta un bucle anidado de `168K` iteraciones consumiendo **178K buffers** (`incidentes/145630Z_INC-605_diagnostico.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-3 / Runbook RB-2. Revisión con `t6 estad CESTA` (`herramientas/145533Z_t6-estad.txt`, `DBA_TAB_STATISTICS` y `DBA_TAB_MODIFICATIONS`), búsqueda con `t6 top 5 elapsed cesta` (`145548Z_t6-top.txt`) y plan real con `DISPLAY_CURSOR` (`incidentes/145630Z_INC-605_diagnostico.txt`).
- **Causa raíz:** Las estadísticas de `T6.CESTA` estaban **bloqueadas (`STATTYPE_LOCKED = ALL`)** con `100` filas (`STALE = YES` tras `168 000` inserts). La tarea automática omite las tablas con estadísticas bloqueadas, por lo que nunca las actualizó y el optimizador eligió `NESTED LOOPS`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se desbloqueó la tabla, se recogieron estadísticas pendientes para probarlas sin riesgo (`168 100` pendientes frente a `100` publicadas) y se publicaron invalidando cursores (`incidentes/145704Z_INC-605_arreglo.txt`; el log recoge el resultado pero no el texto literal de las órdenes, que según las notas son `DBMS_STATS.UNLOCK_TABLE_STATS('T6','CESTA')`, `SET_TABLE_PREFS('T6','CESTA','PUBLISH','FALSE')`, `GATHER_TABLE_STATS('T6','CESTA')`, prueba con `ALTER SESSION SET optimizer_use_pending_statistics = TRUE`, `PUBLISH_PENDING_STATS('T6','CESTA', no_invalidate => FALSE)` y `SET_TABLE_PREFS('T6','CESTA','PUBLISH','TRUE')`).
- **Verificación (archivo de evidencia con todo OK):** En `incidentes/145710Z_INC-605_verificar.txt` (3 OK) y `145704Z_INC-605_arreglo.txt`: `CESTA` tiene **`168 100` filas** (`STALE = NO`, `LOCKED = NO`) y el informe usa **`HASH JOIN`** (`plan 135156276`) con **5795 buffers**.
- **Prevención (qué evitaría que se repita):** No dejar estadísticas bloqueadas en tablas transaccionales que cambian a diario y ejecutar `GATHER_TABLE_STATS` al final del propio proceso de carga nocturna sin depender de la ventana automática.

## Parte G · Incidente 2 · INC-607
- **Síntoma (con números):** El historial del cliente (`ID_CLIENTE = 2746`) tarda `73,2 ms` y realiza **6200 lecturas** por consulta sin usar su índice (`incidentes/145723Z_INC-607_verificar.txt` y `herramientas/145731Z_t6-top.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-3 / Runbook RB-4. Consulta de SPM con `t6 spm lista inc607` (`herramientas/145730Z_t6-spm.txt`, `DBA_SQL_PLAN_BASELINES`), búsqueda con `t6 top 3 elapsed t6_inc607` (`145731Z_t6-top.txt`, `V$SQLSTATS`), plan con `t6 plan 1d7bj2bmw7j1c` (`145736Z_t6-plan.txt`) y simulación sin baselines (`optimizer_use_sql_plan_baselines = FALSE` en `incidentes/145753Z_INC-607_arreglo.txt`).
- **Causa raíz:** Alguien fijó (`FIXED = YES`) manualmente como línea base SPM (`SQL_PLAN_6jv11k80dz3z995a18d93`) un plan de `TABLE ACCESS FULL` (coste `1445`) sin medirlo previamente, obligando al optimizador a descartar el índice `IX_T6_PED_CLIENTE` (coste `13`).
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Se eliminó la línea base defectuosa con `EXEC :n := DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93');` (`incidentes/145753Z_INC-607_arreglo.txt`), permitiendo que el optimizador use el índice.
- **Verificación (archivo de evidencia con todo OK):** En `incidentes/145755Z_INC-607_verificar.txt` (4 OK): no queda ninguna línea base `FIXED`, la consulta usa `INDEX RANGE SCAN` en `IX_T6_PED_CLIENTE` y baja a **15 lecturas por historial** frente a `6200`.
- **Prevención (qué evitaría que se repita):** Nunca fijar (`FIXED = YES`) un plan en SPM sin haber ejecutado antes `DBMS_SPM.EVOLVE_SQL_PLAN_BASELINE` para comprobar su mejora real.

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):** La búsqueda de recuperación de contraseña (`UPPER(email) = 'CLIENTE15598@TIENDASUR.ES'`) hace `TABLE ACCESS FULL` sobre `CLIENTE` consumiendo **1426 lecturas** (`1425 buffers`, coste `396`) por consulta (`incidentes/145804Z_INC-612_verificar.txt` y `herramientas/145824Z_t6-plan.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-5 / Runbook RB-3. Revisión con `t6 top 5 cpu` (`herramientas/145810Z_t6-top.txt`), inspección de índices con `t6 indices CLIENTE` (`145812Z_t6-indices.txt`, `DBA_INDEXES` y `DBA_INDEX_USAGE`), localización con `t6 top 5 elapsed 'UPPER(email)'` (`145818Z_t6-top.txt`) y revisión del plan en `t6 plan 03m1qqt7snmrv` (`145824Z_t6-plan.txt`).
- **Causa raíz:** La aplicación filtra por `UPPER(email)`, por lo que el índice normal `IX_T6_CLI_EMAIL` no sirve; el índice basado en función sobre `UPPER(email)` había sido eliminado el día anterior por un borrado precipitado.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En `incidentes/145842Z_INC-612_arreglo.txt` se creó el índice basado en función en invisible, se recogieron estadísticas de la columna oculta, se validó en sesión y se hizo visible:
  `CREATE INDEX t6.ix_t6_cli_email_upper ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;` · `EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL HIDDEN COLUMNS SIZE 1');` · prueba con `ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;` (`4 buffers`) · `ALTER INDEX t6.ix_t6_cli_email_upper VISIBLE;`.
- **Verificación (archivo de evidencia con todo OK):** En `incidentes/145845Z_INC-612_verificar.txt` (4 OK): existe el índice basado en función `IX_T6_CLI_EMAIL_UPPER`, la búsqueda va por índice (`plan 3689820941`) y hace **4 lecturas** frente a `1426`.
- **Prevención (qué evitaría que se repita):** Consultar `DBA_INDEX_USAGE` durante varias semanas (incluyendo procesos poco frecuentes como el olvido de contraseña) y marcar los índices candidatos como **`INVISIBLE`** durante un periodo de cuarentena antes de ejecutar cualquier `DROP`.

## Parte H · Reflexión
1. **De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.**
   El **despliegue de `BUSCAR_CP_V2` en C17** (corregir el tipo del parámetro de `NUMBER` a `VARCHAR2` para eliminar la conversión implícita `TO_NUMBER("CODIGO_POSTAL")=:B1` en `145006Z_C17_solucionar.txt` y `145210Z_C17_validar.txt`) fue el cambio de mayor impacto y menor riesgo. Sin crear índices extra (sin penalizar redo como en C14) ni fijar planes (como SPM en C18), redujo la **p95 de `368,3 ms` a `0,57 ms` (646 veces más rápida)**, bajó las lecturas de **`5238` a `99` gets** y aumentó el caudal de `2609` a `34 096` búsquedas en 120 s.

2. **Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).**
   En el caso **C13 (`casos/20261129T144432Z_C13_solucionar.txt` y `144449Z_C13_observar.txt`)** practiqué el ciclo completo de estadísticas con red de seguridad (`PUBLISH = FALSE` → `DBA_TAB_PENDING_STATS` → prueba en sesión con `optimizer_use_pending_statistics = TRUE` → publicación → restauración temporal con `RESTORE_TABLE_STATS` desde `DBA_TAB_STATS_HISTORY` → bloqueo con `LOCK_TABLE_STATS`). Aprendí cómo validar un cambio de estadísticas sin afectar al resto de sesiones y cómo revertirlo en segundos si degradase algún plan.