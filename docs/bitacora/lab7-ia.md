He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E018

Uso Claude Code (agente de terminal) con la autorización del profesor, como en el Lab 6. El agente prepara cada Parte: copia el kit, ejecuta los casos y las herramientas del kit en mi contenedor y deja listos los archivos y el mensaje del commit. Los commits, el push y el Pull Request los lanzo yo desde mi terminal. Las respuestas las escribo yo. Hay una entrada por Parte.

## Entrada 1 · Parte A
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
Vamos a seguir con el Lab7
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
cp -r "/mnt/e/Disco/UCAM_trabajos/Admon Bases de Datos/2026-2027/Practica 7/P2_Lab7_v1.0_Estudiante/repo-kit/." .
git checkout -- config/.env.example           # se conserva el del repo: el del kit no añade variables
find scripts/t6 scripts/lab7 docs/plantillas -type f \( -name '*.sh' -o -name '*.py' \) -exec chmod 755 {} +
find scripts/t6 scripts/lab7 docs/plantillas -type f ! -name '*.sh' ! -name '*.py' -exec chmod 644 {} +
bash scripts/t6/instalar.sh
bash scripts/ops/backup-estado.sh lab7-inicio
bash scripts/ops/alumno.sh
cp docs/plantillas/IA.md docs/bitacora/lab7-ia.md && sed -i "s/E0NN/E018/" docs/bitacora/lab7-ia.md
cp docs/plantillas/lab7-respuestas.md docs/bitacora/lab7-respuestas.md && sed -i "s/E0NN/E018/" docs/bitacora/lab7-respuestas.md
caso --preparar
caso --lista
t6 salud
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.6).
- **Propósito (para qué lo necesitaba):** copiar el kit del Tema 6 respetando rutas, comprobar el entorno, hacer la copia en frío del punto de partida y crear el banco T6.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el cp copia el kit al repositorio y el git checkout deja config/.env.example como estaba. Los find ponen 755 a los .sh y .py y 644 al resto, porque al copiar desde /mnt todo sale ejecutable. instalar.sh no cambia la base: comprueba Docker, la instancia abierta, FREEPDB1 en READ WRITE, ARCHIVELOG, 2 CPU, TIENDASUR con 1 000 000 de pedidos, la FRA al 0 % y mi código E018. Después crea los alias caso, t6 e incidente y añade scripts/t6/salidas/ al .gitignore. backup-estado.sh para la base, empaqueta el volumen, calcula las sumas SHA-256 y vuelve a arrancar hasta healthy. caso --preparar crea el esquema T6 (copia de TiendaSur) y la cuenta T6_APP, con sus estadísticas e índices. caso --lista enseña los 23 casos, 10 de ellos con ★. t6 salud dice cuánta carga hay frente a las CPU, en qué se va el tiempo según ASH y qué SQL_ID lo consume.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/20261129T134056Z_00_preparar.txt y docs/bitacora/lab7/evidencia/herramientas/20261129T134057Z_t6-salud.txt

## Entrada 2 · Parte B
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
for f in provocar entender diagnosticar solucionar validar observar; do caso C01 "$f"; done
t6 fra
```
- **Dónde lo usé (parte, script o pregunta):** Parte B, caso C01 (las seis fases).
- **Propósito (para qué lo necesitaba):** medir el throughput y la latencia de la web con 1, 8 y 2 sesiones, ver si el cuello de botella es la CPU y registrar la línea base del panel.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** provocar lanza la aplicación T6_APP con 1 sesión durante 20 s y con 8 sesiones durante 40 s. Cada llamada anota su latencia en T6.APP_LOG. entender calcula por tanda las llamadas por segundo y los percentiles 50 y 95 con PERCENTILE_CONT. diagnosticar compara las muestras de ASH de cada tanda con CPU_COUNT (AAS) y agrupa por evento. solucionar repite la carga con 2 sesiones y guarda en T6.LINEA_BASE el sql_id, el plan, los ms, la CPU y las lecturas por ejecución del panel, sacados de V$SQLSTATS. validar compara 2 con 8 sesiones (throughput y p95) y comprueba la línea base. observar aplica la ley de Little: llamadas/s × latencia media ≈ sesiones. t6 fra mira la ocupación de la FRA.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/20261129T135733Z_C01_provocar.txt, …135734Z_C01_entender.txt, …135735Z_C01_diagnosticar.txt, …135817Z_C01_solucionar.txt, …135818Z_C01_validar.txt y …135819Z_C01_observar.txt

## Entrada 3 · Parte C
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
for c in C03 C04; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso "$c" "$f"; done
  t6 fra
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte C, casos C03 y C04 (las seis fases de cada uno).
- **Propósito (para qué lo necesitaba):** medir el coste de los literales frente a las variables de enlace y a CURSOR_SHARING = FORCE (C03), y encontrar por qué el informe mensual escribe en TEMP (C04).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - **C03.** provocar vacía la shared pool y pide 5000 fichas de cliente concatenando el id en el texto. entender cuenta los cursores que deja en V$SQL, uno por valor. diagnosticar saca los hard parses y el tiempo de análisis de la sesión, agrupa V$SQL por FORCE_MATCHING_SIGNATURE (misma firma, 5000 SQL_ID) y mira V$SYS_TIME_MODEL de la PDB. solucionar repite las 5000 fichas con una variable de enlace. validar compara hard parses, tiempo y cursores. observar repite la versión con literales con ALTER SESSION SET cursor_sharing = FORCE y enseña el texto con :"SYS_B_0".
  - **C04.** provocar crea la cuenta de informes T6_INF y un disparador AFTER LOGON que le pone workarea_size_policy = MANUAL y sort_area_size = 1 MB, y lanza el ranking de 1 000 000 de pedidos. diagnosticar lee V$SQL_WORKAREA (memoria óptima, usada y si fue OPTIMAL u ONE PASS), DBA_TRIGGERS y V$PGASTAT. solucionar borra el disparador y lanza el informe completo y el TOP 100 con la PGA automática. validar y observar comparan bloques de TEMP, tiempo y tipo de pasada.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/20261129T1400xxZ_C03_<fase>.txt (de 140040Z_C03_provocar a 140048Z_C03_observar) y docs/bitacora/lab7/evidencia/casos/20261129T1401xxZ_C04_<fase>.txt (de 140101Z_C04_provocar a 140108Z_C04_observar)

## Entrada 4 · Parte D
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
for c in C07 C08; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso "$c" "$f"; done
  t6 fra
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, casos C07 y C08 (las seis fases de cada uno).
- **Propósito (para qué lo necesitaba):** comparar EXPLAIN PLAN con el plan real de la caché (C07) y encontrar la primera línea del plan donde la estimación E-Rows se separa de las filas reales A-Rows (C08).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - **C07.** provocar lanza 40 búsquedas por código postal desde la aplicación pasando un NUMBER contra una columna de texto. entender mide la p50 y la p95 y enseña el EXPLAIN PLAN con una variable, que predice el índice. diagnosticar busca el cursor en V$SQL (ms y lecturas por ejecución) y saca su plan real con DBMS_XPLAN.DISPLAY_CURSOR, donde el predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1) y la tabla se recorre entera. solucionar lanza la versión que pasa el código postal como texto y enseña su plan con INDEX RANGE SCAN. validar compara las lecturas y la p95. observar muestra la misma trampa con fechas (INTERNAL_FUNCTION).
  - **C08.** provocar ejecuta el listado de clientes de una ciudad y una comunidad con GATHER_PLAN_STATISTICS. entender cuenta los clientes reales y enseña NUM_DISTINCT de cada columna por separado. diagnosticar saca el plan con ALLSTATS LAST (Starts, E-Rows y A-Rows). solucionar crea el grupo de columnas con DBMS_STATS.CREATE_EXTENDED_STATS('T6','CLIENTE','(CIUDAD, COMUNIDAD)'), recoge las estadísticas y repite el plan. validar comprueba la extensión y la nueva estimación. observar lee DBA_STAT_EXTENSIONS y las estadísticas de la columna virtual SYS_STU….
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/20261129T1440xxZ_C07_<fase>.txt (de 144033Z_C07_provocar a 144041Z_C07_observar) y docs/bitacora/lab7/evidencia/casos/20261129T1440xxZ_C08_<fase>.txt (de 144044Z_C08_provocar a 144051Z_C08_observar)

## Entrada 5 · Parte E
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
for c in C12 C13 C14; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso "$c" "$f"; done
  t6 fra
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte E, casos C12, C13 y C14 (las seis fases de cada uno).
- **Propósito (para qué lo necesitaba):** demostrar que unas estadísticas obsoletas cambian el método de unión (C12), cambiar estadísticas con red (C13) y probar un índice nuevo sin que lo vea nadie más (C14).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - **C12.** provocar crea CARRITO con 100 filas y le recoge estadísticas. Después carga 200 000 filas sin volver a recoger y lanza el informe con optimizer_adaptive_plans = FALSE. diagnosticar saca el plan real con ALLSTATS LAST y mira DBA_TAB_MODIFICATIONS y STALE_STATS en DBA_TAB_STATISTICS. solucionar ejecuta DBMS_STATS.GATHER_TABLE_STATS('T6','CARRITO') y repite el plan. observar enseña la tarea automática (DBA_AUTOTASK_CLIENT), sus ventanas y STALE_PERCENT.
  - **C13.** provocar pasa 135 277 pedidos al estado 'E'. diagnosticar confirma STALE = YES, ESTADO sin histograma y PUBLISH = TRUE. solucionar pone PUBLISH = FALSE con SET_TABLE_PREFS, recoge con histograma en ESTADO (pendientes en DBA_TAB_PENDING_STATS), las prueba solo en la sesión con optimizer_use_pending_statistics = TRUE, las publica con PUBLISH_PENDING_STATS y vuelve a poner PUBLISH = TRUE. observar mira DBA_TAB_STATS_HISTORY, restaura con RESTORE_TABLE_STATS, bloquea con LOCK_TABLE_STATS (la recogida da ORA-20005), desbloquea y devuelve PEDIDO a su estado inicial.
  - **C14.** provocar abre el panel del call center 30 veces. diagnosticar saca el plan (TABLE ACCESS FULL) y el inventario de índices de PEDIDO. solucionar crea IX_T6_C14_PEND (estado, canal, fecha_pedido) INVISIBLE ONLINE, comprueba que el plan normal no cambia, lo prueba en una sola sesión con optimizer_use_invisible_indexes = TRUE y lo publica con ALTER INDEX … VISIBLE. observar mide el redo de cambiar el canal de 20 000 pedidos sin el índice, con el índice INVISIBLE y con el índice VISIBLE.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/ de 20261129T144353Z_C12_provocar.txt a 144401Z_C12_observar.txt, de 144422Z_C13_provocar.txt a 144449Z_C13_observar.txt y de 144451Z_C14_provocar.txt a 144514Z_C14_observar.txt

## Entrada 6 · Parte F
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
for c in C17 C18; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso "$c" "$f"; done
  t6 fra
done
t6 awr lista
```
- **Dónde lo usé (parte, script o pregunta):** Parte F, casos C17 y C18 (las seis fases de cada uno) y la lista de instantáneas AWR.
- **Propósito (para qué lo necesitaba):** resolver el INC-604 con el método de los 8 pasos y una ventana AWR antes y después (C17), y recuperar con SQL Plan Management el plan bueno que se perdió tras la recogida de estadísticas (C18).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - **C17.** provocar toma una instantánea con DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT, lanza 3 sesiones con la V1 durante 120 s, toma otra instantánea y registra la línea base ANTES. entender compara la p95 de T6.APP_LOG con el SLO (< 20 ms). diagnosticar va de lo general a lo concreto: ASH por acción, SQL y evento; el top SQL de AWR_PDB_SQLSTAT con los deltas entre las dos instantáneas; el informe ADDM del intervalo; y el plan real con DISPLAY_CURSOR. solucionar mira en DBA_ARGUMENTS el tipo del parámetro de BUSCAR_CP_V1 (NUMBER) y de BUSCAR_CP_V2 (VARCHAR2) y hace una prueba de humo de la V2. validar repite la misma carga con la V2 entre otras dos instantáneas y compara p95, búsquedas, lecturas por ejecución y la línea base. observar saca el plan de la V1 guardado en AWR con DISPLAY_WORKLOAD_REPOSITORY (awr_location => 'AWR_PDB').
  - **C18.** provocar ejecuta el informe de pendientes con histograma en ESTADO (lunes), recoge PEDIDO con METHOD_OPT SIZE 1 (sin histograma) y lo repite (martes), con instantáneas AWR alrededor. entender compara los dos PLAN_HASH_VALUE del mismo SQL_ID. diagnosticar enseña el plan de hoy, el del lunes guardado en AWR, el histograma perdido y DBA_TAB_STATS_HISTORY. solucionar elige en AWR_PDB_SQLSTAT el plan con menos lecturas por ejecución del lunes y lo carga como línea base aceptada con DBMS_SPM.LOAD_PLANS_FROM_AWR. Después ejecuta el informe con las estadísticas del martes, que ya usa la línea base (Note: SQL plan baseline … used). validar comprueba la línea base, el plan y las lecturas. observar lista DBA_SQL_PLAN_BASELINES (el plan nuevo entra como no aceptado) y lanza la evolución, que rechaza el plan nuevo porque es peor.
  - **t6 awr lista** enseña las instantáneas AWR de la PDB con su intervalo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/ de 20261129T144959Z_C17_provocar.txt a 145212Z_C17_observar.txt y de 145226Z_C18_provocar.txt a 145236Z_C18_observar.txt; docs/bitacora/lab7/evidencia/herramientas/20261129T145318Z_t6-awr.txt

## Entrada 7 · Parte G
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- Ejecutado por el agente: incidente --mios; para cada incidente, romper, pistas y verificar, y las herramientas t6
-- (estad, top, plan, spm lista, indices). No se abrieron romper.sql ni verificar.sql. El arreglo se aplicó como SYSDBA
-- en FREEPDB1 con un envoltorio que guarda la salida con mi cabecera en docs/bitacora/lab7/evidencia/incidentes/.
-- INC-605 (RB-2): estadísticas de CESTA bloqueadas con 100 filas y 168 100 reales
EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA')
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'FALSE')
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA')
ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
ALTER SESSION SET optimizer_adaptive_plans = FALSE;
EXPLAIN PLAN FOR SELECT COUNT(*), SUM(p.importe) FROM t6.cesta k JOIN t6.pedido p ON p.id_pedido = k.id_pedido;
ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CESTA', no_invalidate => FALSE)
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'TRUE')
-- INC-607 (RB-4): línea base FIXED con recorrido completo
ALTER SESSION SET optimizer_use_sql_plan_baselines = FALSE;   -- solo para ver qué elegiría el optimizador
EXPLAIN PLAN FOR SELECT /* t6_inc607_historial */ COUNT(*), SUM(p.importe) FROM t6.pedido p WHERE p.id_cliente = :c;
ALTER SESSION SET optimizer_use_sql_plan_baselines = TRUE;
EXEC :n := DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93')
-- INC-612 (RB-3): falta el índice basado en función sobre UPPER(email)
CREATE INDEX t6.ix_t6_cli_email_upper ON t6.cliente (UPPER(email)) INVISIBLE ONLINE TABLESPACE tbs_t6;
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL HIDDEN COLUMNS SIZE 1', no_invalidate => FALSE)
ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;   -- prueba con la consulta real, solo en esta sesión
ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
ALTER INDEX t6.ix_t6_cli_email_upper VISIBLE;
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidentes INC-605, INC-607 e INC-612.
- **Propósito (para qué lo necesitaba):** diagnosticar cada incidente con su playbook (PB-3 y PB-5), aplicar el arreglo mínimo con su runbook (RB-2, RB-4 y RB-3) y dejar la verificación en OK.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):**
  - **INC-605.** Desbloquea las estadísticas de CESTA y pone PUBLISH = FALSE para que la recogida quede pendiente. Recoge, prueba en mi sesión que el informe pasa a HASH JOIN con las pendientes, las publica invalidando los cursores y vuelve a poner PUBLISH = TRUE.
  - **INC-607.** Primero enseña, solo en mi sesión y sin líneas base, que el optimizador elegiría INDEX RANGE SCAN de IX_T6_PED_CLIENTE. Después borra la línea base FIXED que obligaba a recorrer PEDIDO entera.
  - **INC-612.** Crea el índice sobre UPPER(email) invisible y sin bloquear la tabla, y recoge las estadísticas de su columna oculta. Lo prueba solo en mi sesión con optimizer_use_invisible_indexes y lo hace visible para todos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/:
  - INC-605: 20261129T145521Z_INC-605_romper.txt, 145522Z_INC-605_verificar.txt, 145630Z_INC-605_diagnostico.txt, 145704Z_INC-605_arreglo.txt y 145710Z_INC-605_verificar.txt;
  - INC-607: 145722Z_INC-607_romper.txt, 145723Z_INC-607_verificar.txt, 145753Z_INC-607_arreglo.txt y 145755Z_INC-607_verificar.txt;
  - INC-612: 145802Z_INC-612_romper.txt, 145804Z_INC-612_verificar.txt, 145842Z_INC-612_arreglo.txt y 145845Z_INC-612_verificar.txt;
  - y las herramientas t6 en docs/bitacora/lab7/evidencia/herramientas/ de 20261129T1455xxZ a 1458xxZ.

## Entrada 8 · Parte H
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
Sacarlos del índice (Recommended)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente
bash scripts/lab7/09-verificacion-final.sh > /tmp/l7_09_seco.txt     # ensayo: 1 FALLO por 4 PFILE .ora de los Labs 4 y 6
git rm --cached docs/bitacora/lab4/evidencia/config/initFREE_lab4.ora docs/bitacora/lab4/evidencia/config/initFREE_lab4_memoria.ora \
  docs/bitacora/lab6/evidencia/config/20261129T084100Z_02-init_desde_memoria.ora docs/bitacora/lab6/evidencia/config/20261129T084100Z_02-init_desde_spfile.ora
echo 'docs/bitacora/lab*/evidencia/config/*.ora' >> .gitignore
bash scripts/lab7/09-verificacion-final.sh | tee docs/bitacora/lab7/evidencia/09-verificacion-final.txt
git grep -c -F -- "$valor"; git log --all -p | grep -c -F -- "$valor"   # para cada contraseña de config/.env
git log lab6-final..HEAD --format='%an <%ae>' | sort | uniq -c
```
- **Dónde lo usé (parte, script o pregunta):** Parte H (H.1 verificación final y preparación del commit y del PR).
- **Propósito (para qué lo necesitaba):** comprobar la entrega como lo hará el profesor y dejarla en TODO OK sin nada sensible en Git.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el ensayo de la verificación dio un único FALLO, «hay archivos de la base o trazas en Git», porque el script del Lab 7 trata los .ora como archivos de la base. Eran los PFILE que entregué como evidencia en los Labs 4 y 6. git rm --cached los quita del índice sin borrarlos del disco, y siguen en las etiquetas lab4-final y lab6-final. La línea del .gitignore evita que vuelvan a entrar. La verificación definitiva dice TODO OK y queda en la evidencia 09. Los git grep y git log -p con el valor de cada contraseña dan 0 en el árbol y en el historial. El último git log confirma que todos los commits del Lab 7 son míos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/09-verificacion-final.txt
