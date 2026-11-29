He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 6 · E018

Uso Claude Code (agente de terminal) con la autorización del profesor. El agente prepara cada Parte: copia el kit, ejecuta los scripts en mi contenedor y deja listos los archivos y el mensaje del commit. Los commits, el push y el Pull Request los lanzo yo desde mi terminal. Hay una entrada por Parte.

## Entrada 1 · Parte A
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
lee la practica @"Practica 6/P2_Lab6_v1.3_Estudiante/P2_Lab 6 Oracle DBA Operations v1.2 - Estudiante.pdf"  para tomar contexto
comencemos, si veo que se alarga mucho o no me da tiempo te digo que hagas los commits tu
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Añadido a scripts/deployment/env/00-config.sh (en lugar de sustituirlo por el del kit, para conservar $PWD del Lab 3)
export EVID_LAB6="docs/bitacora/lab6/evidencia"
export SQLPATH="$PWD"
# Añadido a config/.env.example
APP_ACADEMIA_PWD=""
ANA_GARCIA_PWD=""
ESTUDIANTE=""
# Comandos ejecutados por el agente
chmod 644 scripts/lab6/*.sql scripts/ops/*.sql docs/plantillas/IA.md
chmod 755 scripts/lab6/*.sh scripts/ops/*.sh scripts/ops/*.py
mkdir -p "$EVID_LAB6"/{script,spool,config}
bash scripts/ops/alumno.sh
bash scripts/ops/backup-estado.sh lab6-inicio | tee "$EVID_LAB6/script/$(ts)_00-backup-lab6-inicio.script.log"
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.5).
- **Propósito (para qué lo necesitaba):** comprobar que partía del final del Lab 5, copiar el kit respetando rutas, rellenar config/.env y hacer la copia en frío del punto de partida.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** las dos líneas de 00-config.sh crean la ruta de la evidencia del Lab 6 y hacen que SQLcl lea login.sql desde la raíz del repositorio, para que mi código salga en el prompt. Los chmod dejan los .sh y .py como ejecutables y el resto como lectura, porque al copiar desde /mnt todo sale ejecutable. alumno.sh valida E018, genera login.sql y el bloque del glogin.sql del contenedor, y muestra la cabecera. backup-estado.sh para la base, empaqueta el volumen con tar y gzip, calcula las sumas SHA-256 y vuelve a arrancar hasta healthy.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T073304Z_00-backup-lab6-inicio.script.log

Firmado: César Pérez Montero

## Entrada 2 · Parte B
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
comencemos, si veo que se alarga mucho o no me da tiempo te digo que hagas los commits tu
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
bash scripts/ops/ro.sh scripts/ops/turno.sql | tee "$EVID_LAB6/script/$(ts)_01-turno.script.log"
bash scripts/ops/ro.sh scripts/lab6/01-automatizacion.sql freepdb1
# Consulta auxiliar (sin evidencia) para agrupar los ORA- de 24 h y explicar la línea base
SELECT REGEXP_SUBSTR(message_text,'ORA-[0-9]{5}') err, COUNT(*) n FROM v$diag_alert_ext
 WHERE originating_timestamp > SYSTIMESTAMP - INTERVAL '1' DAY AND message_text LIKE '%ORA-%'
 GROUP BY REGEXP_SUBSTR(message_text,'ORA-[0-9]{5}') ORDER BY n DESC;
```
- **Dónde lo usé (parte, script o pregunta):** Parte B (B.1 y B.2); preguntas 1 y 2.
- **Propósito (para qué lo necesitaba):** ejecutar la lista de turno y la revisión del mantenimiento automático, y saber de qué errores se componía el recuento de 24 h.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** turno.sql responde, con C##OPS_RO y sin cambiar nada, a siete preguntas fijas: contenedor e identidad, estado de la instancia y la base, PDB abiertas, errores ORA- del alert log en 24 h, tablespaces por encima del 85 % de su máximo, sesiones bloqueadas y alertas pendientes. 01-automatizacion.sql, por el servicio de la PDB, lista las tareas de AutoTask, las ventanas del Scheduler con su hora y duración, los umbrales de espacio de MMON, la configuración de AWR y los trabajos del Scheduler. La consulta auxiliar cuenta los mensajes del alert log (en su versión XML) de las últimas 24 h que contienen ORA- y los agrupa por número de error.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T075834Z_01-turno.script.log y docs/bitacora/lab6/evidencia/spool/20261129T075852Z_01-automatizacion.spool.log

## Entrada 3 · Parte C
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
omite el tiempo realista
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/lab6/02-pfile-so.sh preparar
bash scripts/ops/sysdba.sh scripts/lab6/02-parametros.sql "$EVID_LAB6/script/$(ts)_02-parametros.script.log"
bash scripts/lab6/02-pfile-so.sh comparar
bash scripts/lab6/02-estados-pdb.sh | tee "$EVID_LAB6/script/$(ts)_02-estados-pdb.script.log"
```
- **Dónde lo usé (parte, script o pregunta):** Parte C (C.1, C.2 y C.3); preguntas 3, 4 y 5.
- **Propósito (para qué lo necesitaba):** hacer la red de seguridad de los parámetros, probar SCOPE y RESET, pasar FREEPDB1 por sus estados y comprobar SAVE STATE con dos reinicios.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 02-pfile-so.sh crea dentro del volumen la carpeta lab6 para los PFILE y después los copia a la evidencia. 02-parametros.sql guarda dos PFILE (desde el SPFILE y desde la memoria), clasifica los parámetros en estáticos, inmediatos y diferidos, provoca ORA-02095, pone db_files=250 solo en el SPFILE, lo deshace con RESET y provoca ORA-65040 desde la PDB. 02-estados-pdb.sh abre FREEPDB1 en READ ONLY (ORA-16000 y ORA-65019, y luego FORCE), en RESTRICTED (ORA-01035 para C##OPS_RO), descarta el estado guardado y reinicia (queda MOUNTED, con ORA-01109); después la abre, guarda el estado, reinicia otra vez y valida el arranque con validar-arranque.sql.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T084058Z_02-parametros.script.log y docs/bitacora/lab6/evidencia/script/20261129T084601Z_02-estados-pdb.script.log

## Entrada 4 · Parte D
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/ops/sysdba.sh scripts/lab6/03-servicio.sql "$EVID_LAB6/script/$(ts)_03-servicio.script.log"
bash scripts/lab6/03-cuenta-app.sh | tee "$EVID_LAB6/script/$(ts)_03-cuenta-app.script.log"
bash scripts/lab6/03-sesiones.sh | tee "$EVID_LAB6/script/$(ts)_03-sesiones.script.log"
```
- **Dónde lo usé (parte, script o pregunta):** Parte D (D.1, D.2 y D.3); preguntas 6, 7 y 8.
- **Propósito (para qué lo necesitaba):** crear el servicio de la aplicación de matrículas y su cuenta local, y seguir una sesión de principio a fin para cancelarla y terminarla.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 03-servicio.sql crea y arranca academia_app con DBMS_SERVICE si no existe, muestra los servicios que existen (DBA_SERVICES) y los arrancados (V$ACTIVE_SERVICES), y guarda el estado de la PDB para que el servicio vuelva tras un reinicio. 03-cuenta-app.sh lee la contraseña de config/.env y crea APP_ACADEMIA como cuenta local, con CREATE SESSION, SELECT/UPDATE directos sobre ACA_ESTUDIANTES y cuota 0. 03-sesiones.sh conecta la aplicación por el listener, la identifica con módulo, acción y cliente, deja un UPDATE sin confirmar, la observa uniendo V$SESSION, V$PROCESS y V$TRANSACTION, le aplica CANCEL SQL (cae la llamada, la transacción sigue) y después KILL SESSION (se deshace el UPDATE), y comprueba qué ve SYSOPER.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T084944Z_03-servicio.script.log , docs/bitacora/lab6/evidencia/script/20261129T084945Z_03-cuenta-app.script.log , docs/bitacora/lab6/evidencia/script/20261129T084946Z_03-sesiones.script.log

## Entrada 5 · Parte E
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/lab6/04-tres-miradas.sh | tee "$EVID_LAB6/script/$(ts)_04-tres-miradas.script.log"
bash scripts/ops/ro.sh scripts/lab6/04-diccionario.sql
bash scripts/ops/sysdba.sh scripts/lab6/04-deltas.sql "$EVID_LAB6/script/$(ts)_04-deltas.script.log"
```
- **Dónde lo usé (parte, script o pregunta):** Parte E (E.1, E.2 y E.3); preguntas 9 y 10.
- **Propósito (para qué lo necesitaba):** comparar lo que ve la misma consulta según la identidad y el contenedor, ver de dónde salen las vistas del diccionario y medir una carga con deltas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 04-tres-miradas.sh ejecuta la misma consulta (USER_TABLES, ALL_TABLES, ALL_USERS, DBA_USERS, CDB_USERS y V$DATAFILE) con C##OPS_RO en la raíz, con C##OPS_RO en FREEPDB1 y con APP_ACADEMIA por academia_app. 04-diccionario.sql cuenta las X$, V$ y GV$, muestra que V$INSTANCE es GV$INSTANCE filtrada por instancia, que V$SESSION y DBA_USERS son sinónimos públicos, busca las vistas de cuotas en DBA_TAB_COMMENTS y DBA_COL_COMMENTS y lista el CONTAINER_DATA de C##OPS_RO. 04-deltas.sql toma dos fotos de DB time, DB CPU, lecturas lógicas y ejecuciones antes y después de 10 recorridos completos de TIENDASUR.PEDIDO y las resta.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T085118Z_04-tres-miradas.script.log , docs/bitacora/lab6/evidencia/spool/20261129T085133Z_04-diccionario.spool.log , docs/bitacora/lab6/evidencia/script/20261129T085135Z_04-deltas.script.log

## Entrada 6 · Parte F
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hehco
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/ops/sysdba.sh scripts/lab6/05-almacenamiento.sql "$EVID_LAB6/script/$(ts)_05-almacenamiento.script.log"
bash scripts/lab6/05-resumable.sh | tee "$EVID_LAB6/script/$(ts)_05-resumable.script.log"
bash scripts/ops/sysdba.sh scripts/lab6/05-hwm-shrink.sql "$EVID_LAB6/script/$(ts)_05-hwm-shrink.script.log"
```
```sql
-- Consulta auxiliar (sin evidencia) para medir cuánto duró la suspensión
SELECT TO_CHAR(originating_timestamp,'HH24:MI:SS.FF3') t, SUBSTR(message_text,1,110) msg FROM v$diag_alert_ext
 WHERE message_text LIKE '%resumable session%' AND originating_timestamp > SYSTIMESTAMP - INTERVAL '30' MINUTE
 ORDER BY originating_timestamp;
```
- **Dónde lo usé (parte, script o pregunta):** Parte F (F.1, F.2 y F.3); preguntas 11 a 14.
- **Propósito (para qué lo necesitaba):** crear el tablespace del histórico con techo, provocar los errores de cuota, convertir un fallo de espacio en una pausa y recuperar espacio con SHRINK.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 05-almacenamiento.sql crea TBS_ACADEMIA_HIST (10 MB, AUTOEXTEND de 5 MB, máximo 40 MB), lo mide de tres formas (asignado, libre y máximo), lista los segmentos de TBS_ACADEMIA, crea CARGA_HIST sin contraseña y sin cuota (ORA-01950 en el primer INSERT por la creación diferida), le da 2 MB (ORA-01536 con 5000 filas), prueba una cuota sobre TEMP (ORA-30041) y fija el umbral de MMON en 80/95. 05-resumable.sh lanza la carga de 20 000 filas desde la aplicación con RESUMABLE; la sentencia se suspende por la cuota, el DBA la amplía a 30 MB y la carga termina sola. 05-hwm-shrink.sql borra el 90 %, muestra que el segmento no encoge y lo compacta con ENABLE ROW MOVEMENT y SHRINK SPACE. La consulta auxiliar lee del alert log la hora de la suspensión y la de la reanudación.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T085343Z_05-almacenamiento.script.log , docs/bitacora/lab6/evidencia/script/20261129T085351Z_05-resumable.script.log , docs/bitacora/lab6/evidencia/script/20261129T085409Z_05-hwm-shrink.script.log

## Entrada 7 · Parte G
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/lab6/06-gobierno-acceso.sh | tee "$EVID_LAB6/script/$(ts)_06-gobierno-acceso.script.log"
bash scripts/lab6/06-probar-acceso.sh | tee "$EVID_LAB6/script/$(ts)_06-probar-acceso.script.log"
bash scripts/lab6/06-cascada.sh | tee "$EVID_LAB6/script/$(ts)_06-cascada.script.log"
```
- **Dónde lo usé (parte, script o pregunta):** Parte G (G.1, G.2 y G.3); preguntas 15 y 16.
- **Propósito (para qué lo necesitaba):** montar el gobierno del acceso (perfil, roles funcionales y cuenta nominal), pagar la deuda de privilegios directos de APP_ACADEMIA, validarlo con las identidades reales y ver qué revocación cae en cascada.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 06-gobierno-acceso.sh lee la contraseña de ANA_GARCIA de config/.env y ejecuta 06-gobierno-acceso.sql: consulta el perfil DEFAULT, crea PRF_PERSONAS (3 intentos, bloqueo de 1 minuto, vida de 90 días, función de verificación; ORA-28003 con una contraseña corta), crea tres roles (lectura con SELECT ANY TABLE ON SCHEMA, secretaría con UPDATE solo de la columna ESTADO y aplicación), da de alta a ANA_GARCIA, quita a APP_ACADEMIA los privilegios sueltos (incluidos INSERT y RESUMABLE de la Parte F) y le da su rol. 06-probar-acceso.sh entra como Ana (lee las dos tablas, cambia ESTADO, ORA-41900 al cambiar el nombre o borrar), comprueba que la aplicación sigue funcionando (ORA-00942 en el histórico), la bloquea con tres contraseñas erróneas (LOCKED(TIMED), ORA-28000) y la desbloquea. 06-cascada.sh crea U6_A y U6_B, prueba que revocar un privilegio de sistema dado con ADMIN OPTION no cae en cascada y uno de objeto con GRANT OPTION sí, y borra los dos usuarios.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T085648Z_06-gobierno-acceso.script.log , docs/bitacora/lab6/evidencia/script/20261129T085649Z_06-probar-acceso.script.log , docs/bitacora/lab6/evidencia/script/20261129T085702Z_06-cascada.script.log

## Entrada 8 · Parte H
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (scripts del kit, sin cambios)
bash scripts/ops/sysdba.sh scripts/lab6/07-objetos.sql "$EVID_LAB6/script/$(ts)_07-objetos.script.log"
bash scripts/ops/ro.sh scripts/lab6/07-memoria.sql | tee "$EVID_LAB6/script/$(ts)_07-memoria.script.log"
bash scripts/ops/ro.sh scripts/lab6/07-archivos-criticos.sql | tee "$EVID_LAB6/script/$(ts)_07-archivos-criticos.script.log"
docker exec oralab-26ai ls -l /opt/oracle/product/26ai/dbhomeFree/dbs/
bash scripts/lab6/07-adr-trazas.sh | tee "$EVID_LAB6/script/$(ts)_07-adr-trazas.script.log"
# Comprobación auxiliar (sin evidencia): dónde vive realmente dbs/
docker exec oralab-26ai bash -c 'ls -ld /opt/oracle/product/26ai/dbhomeFree/dbs; readlink -f /opt/oracle/product/26ai/dbhomeFree/dbs/spfileFREE.ora'
```
- **Dónde lo usé (parte, script o pregunta):** Parte H (H.1 a H.4); preguntas 17, 18 y 19.
- **Propósito (para qué lo necesitaba):** ver cómo se invalidan los objetos y cómo se reparan, leer la memoria y sus advisors, inventariar los archivos críticos, recorrer el ADR y trazar la sesión de la aplicación.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 07-objetos.sql copia ACA_ESTUDIANTES a ACA_EST_LAB6 con un índice, dos vistas y una función, y cambia columnas para ver qué se invalida (nada con una columna nueva, solo la vista que usa la columna, y en cascada la función); deja que una llamada recompile, recompila el esquema con UTL_RECOMP, deja el índice UNUSABLE con un MOVE y lo reconstruye, y prueba la papelera con DROP y PURGE. 07-memoria.sql lee la SGA por componentes, sus movimientos, la PGA, los procesos con más PGA y los advisors de SGA y PGA. 07-archivos-criticos.sql lista los control files, el redo, el SPFILE, el password file, la FRA, los archivados, la última pieza RMAN y V$PWFILE_USERS. 07-adr-trazas.sh muestra V$DIAG_INFO, el alert log en texto y en XML, los problemas e incidentes, adrci, y activa con DBMS_MONITOR la traza de la sesión de la aplicación para leerla en bruto y con tkprof. La comprobación auxiliar muestra que dbs/ es un enlace al volumen.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T085847Z_07-objetos.script.log , docs/bitacora/lab6/evidencia/script/20261129T085853Z_07-memoria.script.log , docs/bitacora/lab6/evidencia/script/20261129T085858Z_07-archivos-criticos.script.log , docs/bitacora/lab6/evidencia/script/20261129T085902Z_07-adr-trazas.script.log , docs/bitacora/lab6/evidencia/spool/20261129T085856Z_07-memoria.spool.log , docs/bitacora/lab6/evidencia/spool/20261129T085901Z_07-archivos-criticos.spool.log

## Entrada 9 · Parte I
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente: abrir cada incidente y diagnosticar en solo lectura
bash scripts/lab6/08-guardia.sh incidente N | tee "$EVID_LAB6/script/$(ts)_08-inc60N-ticket.script.log"
bash scripts/ops/ro.sh scripts/lab6/08-diagnostico.sql | tee "$EVID_LAB6/script/$(ts)_08-diagnostico.script.log"
bash scripts/ops/ro.sh scripts/ops/turno.sql      # INC-602
docker exec oralab-26ai lsnrctl status            # INC-602
bash scripts/ops/app.sh scripts/lab6/06-app-sigue.sql   # validación por el camino de la aplicación
```
```sql
-- Intervenciones (una por incidente, como SYSDBA con scripts/ops/sysdba.sh)
-- INC-601
ALTER SYSTEM KILL SESSION '176,18528' IMMEDIATE;
-- INC-602
ALTER SESSION SET CONTAINER = FREEPDB1;
EXEC DBMS_SERVICE.START_SERVICE('academia_app')
ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;
-- INC-603
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER USER app_academia ACCOUNT UNLOCK;
-- Consultas auxiliares (sin evidencia): mensajes del alert log de los últimos 5 minutos sobre servicios y KILL, y estado de APP_ACADEMIA
SELECT TO_CHAR(originating_timestamp,'HH24:MI:SS') t, SUBSTR(message_text,1,120) msg FROM v$diag_alert_ext
 WHERE originating_timestamp > SYSTIMESTAMP - INTERVAL '5' MINUTE
   AND (UPPER(message_text) LIKE '%ACADEMIA%' OR message_text LIKE '%KILL%' OR message_text LIKE '%SERVICE%') ORDER BY 1;
SELECT username, account_status, lock_date, profile FROM dba_users WHERE username = 'APP_ACADEMIA';
```
- **Dónde lo usé (parte, script o pregunta):** Parte I (INC-601, INC-602 e INC-603); pregunta 20. Los postmortems de lab6-guardia.md los escribo yo.
- **Propósito (para qué lo necesitaba):** diagnosticar cada incidente con evidencia antes de tocar nada, aplicar la intervención más pequeña y validar desde la aplicación.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 08-diagnostico.sql, con C##OPS_RO, muestra quién espera y por culpa de quién, la fila exacta, los bloqueos TX/TM, el undo del bloqueador, el historial de ASH, los servicios que existen pero no están arrancados y las cuentas no OPEN con su perfil. KILL SESSION termina solo la sesión bloqueadora; su UPDATE sin confirmar se deshace y la sesión que esperaba continúa. START_SERVICE vuelve a anunciar el servicio al listener y SAVE STATE hace que vuelva tras un reinicio. ACCOUNT UNLOCK desbloquea solo la cuenta de la aplicación, que estaba en LOCKED (bloqueo manual) y no en LOCKED(TIMED). La consulta del alert log muestra a qué hora se paró y se arrancó el servicio y el KILL.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** los 17 archivos docs/bitacora/lab6/evidencia/script/20261129T0901*-0903*_08-*.script.log (ticket, diagnóstico, intervención y validación de cada incidente)

## Entrada 10 · Parte J
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (script del kit y control de seguridad del enunciado, sin cambios)
bash scripts/lab6/09-verificacion-final.sh | tee "$EVID_LAB6/script/$(ts)_09-verificacion-final.script.log"
git ls-files | grep -E "\.env$|backups/|\.(dbf|ctl|arc|bkp)$" || echo "Nada sensible en Git"
grep -rniE "(pwd|password|identified by) *= *\"?[A-Za-z0-9]" scripts docs | grep -v "\.env.example" || echo "Sin contraseñas en claro"
```
- **Dónde lo usé (parte, script o pregunta):** Parte J (J.1 y J.2). Las respuestas de lab6-respuestas.md y los postmortems los escribí yo; el agente me pasó mis cifras de cada evidencia, ordenadas en un archivo de notas fuera del repositorio.
- **Propósito (para qué lo necesitaba):** comprobar en la base y en el repositorio todo lo que pide el laboratorio antes del Pull Request, y que no subo ningún secreto ni archivo de la base.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 09-verificacion-final.sh hace unas cuarenta comprobaciones de solo lectura agrupadas por Parte (copia, estados, servicio, cuentas, tablespace, roles, objetos, evidencias) y aplica las reglas de autoría (código de alumno, lab6-ia.md, archivos de agente, commits con coautor de IA, marcas de texto generado y cabeceras). El primer grep busca archivos prohibidos versionados (.env, backups, datafiles, control files, archivados y piezas RMAN) y el segundo, contraseñas escritas en claro en scripts y docs.
- **Evidencia de ejecución (archivo de docs/bitacora/lab6/evidencia con mi cabecera):** docs/bitacora/lab6/evidencia/script/20261129T092354Z_09-verificacion-final.script.log
