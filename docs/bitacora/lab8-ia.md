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
