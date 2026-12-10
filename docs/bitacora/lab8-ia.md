He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E018

Uso Claude Code (agente de terminal) con la autorización del profesor, como en los Labs 6 y 7. El agente prepara cada Parte: copia el kit, ejecuta los casos y las herramientas del kit en mi contenedor y deja listos los archivos y el mensaje del commit. Los commits, el push y el Pull Request los lanzo yo desde mi terminal. Las respuestas las escribo yo. Hay una entrada por Parte.

## Entrada 1 · Parte A
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
procede con la practica 8 como hicimos con la practica 7
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts son los del kit, sin cambios)
git switch main && git pull
cp -r "/mnt/e/Disco/UCAM_trabajos/Admon Bases de Datos/2026-2027/Practica 8/P2_Lab8_v1.0_Estudiante/repo-kit/." .
git checkout -- config/.env.example           # se conserva el del repo: el del kit no añade variables
find scripts/t8 scripts/lab8 scripts/ops/autoria.py docs/plantillas -type f \( -name '*.sh' -o -name '*.py' \) -exec chmod 755 {} +
find scripts/t8 scripts/lab8 docs/plantillas -type f ! -name '*.sh' ! -name '*.py' -exec chmod 644 {} +
bash scripts/t8/instalar.sh
bash scripts/ops/backup-estado.sh lab8-inicio
bash scripts/ops/alumno.sh
caso8 --preparar
caso8 --lista
incidente8 --mios
cp docs/plantillas/IA.md docs/bitacora/lab8-ia.md
cp docs/plantillas/lab8-respuestas.md docs/bitacora/lab8-respuestas.md
sed -i "s/E0NN/E018/" docs/bitacora/lab8-*.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.4).
- **Propósito (para qué lo necesitaba):** copiar el kit del Tema 8 respetando rutas, comprobar el entorno, hacer una copia en frío del punto de partida, crear el banco U8 y saber cuáles son mis dos incidentes.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el cp copia el kit al repositorio y el git checkout deja config/.env.example como estaba. Los find ponen 755 a los .sh y .py y 644 al resto, porque al copiar desde /mnt todo sale ejecutable. instalar.sh no cambia la base: comprueba Docker, la instancia abierta, FREEPDB1 en READ WRITE, el undo en UNDOTBS1, la FRA al 0 % y mi código E018; después crea los alias caso8, t8 e incidente8 y añade scripts/t8/salidas/ al .gitignore. backup-estado.sh para la base, empaqueta el volumen, calcula las sumas SHA-256 y vuelve a arrancar hasta healthy. caso8 --preparar crea el esquema U8 con 10 000 cuentas y 200 000 movimientos y deja el undo en UNDOTBS1. caso8 --lista enseña los 15 casos, 11 con ★. incidente8 --mios dice que con la semilla 18 me tocan INC-807 (ORA-00054) e INC-804 (ORA-01555). Los cp y el sed crean la declaración de IA y las respuestas con mi código.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261210T064727Z_00_preparar.txt

## Entrada 2 · Parte B
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts del kit, sin cambios): las seis fases de cada caso, en orden
for c in C13 C01 C02 C03 C04 C09 C14; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso8 $c $f; done
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte B (C13, C01, C02, C03, C04, C09 y C14).
- **Propósito (para qué lo necesitaba):** provocar cada problema de bloqueos y de lectura consistente en mi base, diagnosticarlo con las vistas de Oracle, aplicar la solución y dejar la evidencia de las seis fases.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el bucle lanza las seis fases de cada caso. provocar deja la base en el estado del problema (sesiones abiertas en segundo plano o el procedimiento defectuoso); entender reproduce el síntoma del usuario; diagnosticar consulta V$SESSION (BLOCKING_SESSION, ROW_WAIT_OBJ#), V$LOCK, V$LOCKED_OBJECT, el alert log y la traza del interbloqueo; solucionar aplica el arreglo (SAVEPOINT, KILL SESSION y MAX_IDLE_BLOCKER_TIME, FOR UPDATE ordenado, índice ONLINE en la FK, SKIP LOCKED y DDL_LOCK_TIMEOUT, SET TRANSACTION READ ONLY); validar lo comprueba con datos y observar resume y deja el banco como estaba. Los siete validar dieron todo OK (26 comprobaciones).
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/ (de 20261210T065308Z_C13_provocar.txt a 20261210T065609Z_C14_observar.txt)

## Entrada 3 · Parte C
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente (los scripts del kit, sin cambios): las seis fases de cada caso, en orden
for c in C05 C06 C12 C15; do
  for f in provocar entender diagnosticar solucionar validar observar; do caso8 $c $f; done
done
```
- **Dónde lo usé (parte, script o pregunta):** Parte C (C05, C06, C12 y C15).
- **Propósito (para qué lo necesitaba):** provocar en mi base los dos errores del undo (ORA-01555 y ORA-30036), una caída con SHUTDOWN ABORT y un borrado confirmado por error; medirlos con las vistas del undo y el alert log, arreglarlos y dejar la evidencia de las seis fases.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el bucle lanza las seis fases de cada caso. En C05 y C06 el kit pone a la PDB un undo de 10 MB sin autoextensión (UNDO_L8); diagnosticar lee DBA_DATA_FILES, V$UNDOSTAT (SSOLDERRCNT, NOSPACEERRCNT), DBA_UNDO_EXTENTS por estado y el alert log; solucionar amplía el fichero a 200 MB con autoextensión (y en C05 sube UNDO_RETENTION a 1800 s); observar vuelve a UNDOTBS1. C12 confirma un cambio, deja otro sin confirmar, hace SHUTDOWN ABORT, lee el alert log y arranca con STARTUP (recuperación de la instancia). C15 recupera con INSERT ... SELECT ... AS OF SCN las filas borradas, mide el redo con TEMP_UNDO_ENABLED y cambia UNDO_TABLESPACE en caliente. Los cuatro validar dieron todo OK (12 comprobaciones). Las evidencias de C12 tomadas con la instancia parada (provocar, entender y diagnosticar) solo llevan el código de alumno en la cabecera, porque la hora, el contenedor, el DBID y el SCN se leen de la base.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/ (de 20261210T070500Z_C05_provocar.txt a 20261210T070729Z_C15_observar.txt)

## Entrada 4 · Parte D
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-807 (PB-8 C, y después A): diagnóstico, intento con espera, corte del bloqueador y script corregido
ALTER SESSION SET CURRENT_SCHEMA = U8;
ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(15));          -- ORA-00054 al instante (ddl_lock_timeout = 0)
SELECT lo.session_id AS sid, s.serial#, s.module, s.action, s.status, s.last_call_et AS seg_inactiva, lo.locked_mode
FROM   v$locked_object lo JOIN dba_objects o ON o.object_id = lo.object_id JOIN v$session s ON s.sid = lo.session_id
WHERE  o.owner = 'U8' AND o.object_name = 'PAGO_PENDIENTE';
SELECT s.sid, t.start_time, t.used_urec, t.status FROM v$transaction t JOIN v$session s ON s.taddr = t.addr WHERE s.module = 'INC-807';
ALTER SESSION SET ddl_lock_timeout = 60;
ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(15));          -- vuelve a fallar a los 60 s: el cobro está abandonado
-- t8 matar 58   ->  ALTER SYSTEM KILL SESSION '58,6437' IMMEDIATE
-- /tmp/t8/mantenimiento_807.sql: se añade «ALTER SESSION SET ddl_lock_timeout = 60;» antes del ALTER TABLE y se ejecuta como U8

-- INC-804 (PB-8 E): diagnóstico y arreglo del undo
SELECT name, value FROM v$parameter WHERE name IN ('undo_tablespace', 'undo_retention', 'temp_undo_enabled');
SELECT tablespace_name, status, SUM(bytes) FROM dba_undo_extents GROUP BY tablespace_name, status;
SELECT begin_time, undoblks, maxquerylen, tuned_undoretention, ssolderrcnt, nospaceerrcnt FROM v$undostat;
ALTER DATABASE DATAFILE '<fichero de UNDO_L8>' RESIZE 200M;
ALTER DATABASE DATAFILE '<fichero de UNDO_L8>' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;
ALTER SYSTEM SET undo_retention = 2700;
```
Los archivos completos están en las evidencias `incidentes/…_INC-807_diagnostico.txt`, `…_INC-807_arreglo1.txt`, `…_INC-807_mantenimiento.txt`, `…_INC-804_diagnostico.txt` y `…_INC-804_arreglo.txt`.
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidentes INC-807 e INC-804.
- **Propósito (para qué lo necesitaba):** romper mis dos incidentes, diagnosticarlos con el playbook PB-8 y las herramientas t8, arreglar el síntoma y la causa y dejar verificar en OK.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** en INC-807, el primer ALTER TABLE reproduce el ORA-00054: el DDL pide la tabla en exclusiva y no espera. V$LOCKED_OBJECT y V$SESSION dicen que la sesión 58 (INC-807 · cobro) tiene PAGO_PENDIENTE en RX(3), está INACTIVE y su transacción (un UPDATE a 'COBRANDO') sigue abierta. Con ddl_lock_timeout = 60 el DDL espera 60 s y vuelve a fallar, porque el cobro estaba abandonado. Por eso se termina la sesión 58 (su UPDATE se deshace) y el script de mantenimiento lleva ahora ddl_lock_timeout = 60, para que espere a los cobros normales en vez de fallar. En INC-804, las consultas leen el undo de la PDB: UNDO_L8 de 10 MB fijo, UNDO_RETENTION de 300 s, casi todo UNEXPIRED y un ORA-01555 en V$UNDOSTAT y en el alert log. El arreglo agranda el fichero a 200 MB con autoextensión hasta 2 GB y sube la retención a 2700 s (45 min), más que los 38 min del informe.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261210T071444Z_INC-807_verificar.txt y docs/bitacora/lab8/evidencia/incidentes/20261210T071558Z_INC-804_verificar.txt (todo OK), con el resto de evidencias de los dos incidentes en la misma carpeta.

## Entrada 5 · Parte E
- **Herramienta:** Claude Code (Claude Opus 5.5), agente en la terminal de VS Code con acceso a WSL.
- **Prompt (literal, copiado tal cual):**
```text
hecho
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Ejecutado por el agente
cp ".../repo-kit/docs/plantillas/lab8-respuestas.md" docs/bitacora/lab8-respuestas.md   # mis respuestas, escritas por mí en esa copia
bash scripts/lab8/09-verificacion-final.sh                                                # ensayo: 1 FALLO (objetos inválidos en U8)
```
```sql
SELECT object_name, object_type, status FROM dba_objects WHERE owner = 'U8' AND status <> 'VALID';   -- L8_PAGAR INVALID
ALTER PROCEDURE u8.l8_pagar COMPILE;
SELECT COUNT(*) AS invalidos_u8 FROM dba_objects WHERE owner = 'U8' AND status <> 'VALID';           -- 0
```
```bash
bash scripts/lab8/09-verificacion-final.sh | tee docs/bitacora/lab8/evidencia/09-verificacion-final.txt
```
- **Dónde lo usé (parte, script o pregunta):** Parte E (E.1 y E.2).
- **Propósito (para qué lo necesitaba):** pasar mis respuestas al archivo del repositorio, comprobar la entrega con la verificación final y corregir lo que fallara antes del PR.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el cp copia al repositorio las respuestas que escribí. La primera verificación dio un FALLO: el procedimiento U8.L8_PAGAR estaba INVALID, porque depende de PAGO_PENDIENTE y un ALTER TABLE sobre esa tabla (el de INC-807 o el de C09) lo invalidó. La primera consulta lista los objetos no válidos de U8; ALTER PROCEDURE ... COMPILE lo vuelve a compilar sin errores y la última cuenta los inválidos (0). La verificación final vuelve a revisar el kit, las seis fases de los once casos, mis dos incidentes, que nadie espere y que no haya objetos inválidos, las respuestas, la higiene de Git y la autoría, y termina en TODO OK.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261210T073634Z_INC-807_recompilar.txt y docs/bitacora/lab8/evidencia/09-verificacion-final.txt
