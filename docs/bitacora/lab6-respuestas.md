# Lab 6 · Respuestas · E018

Cada respuesta cita la evidencia (archivo y valor).

## Bitácora

### Línea base de errores ORA- (Parte B)

En la lista de turno inicial (`20261129T075834Z_01-turno.script.log`), el contador de errores `ORA-` en 24 horas arroja un valor de **21**, desglosado mediante consulta auxiliar a `V$DIAG_ALERT_EXT` en dos grupos esperados: **16 apariciones de `ORA-00800`** (*Set Priority Failed* `[LGWR]`/`[VKTM]`, generadas entre el 28/11 a las 19:56 y el 29/11 a las 07:40 por los reinicios y copias en frío) y **5 errores de ensayos previos descartados** del 28/11 entre las 20:10 y las 20:18 (`ORA-65019` ×2, `ORA-01536` ×1, `ORA-00031` ×1 y `ORA-00000` ×1). Esta cifra constituye nuestra línea base operativa normal: un recuento en torno a 21 errores en 24 h tras reinicios no supone una alarma, mientras que un incremento brusco sobre ella (por ejemplo, triplicar el volumen) sí justificaría investigar un incidente.

### Ruido conocido del arranque (Parte C)

En la validación tras el reinicio (`20261129T084601Z_02-estados-pdb.script.log`), los mensajes **`ORA-00800` (*Set Priority Failed* en `[LGWR]`/`[VKTM]`, 4 ocurrencias)** corresponden a ruido conocido del entorno contenedorizado, ya que Linux impide a Oracle elevar la prioridad de planificación de dichos procesos en segundo plano en cada arranque y no deben perseguirse como fallo. Por el contrario, los **`ORA-65019` (2 ocurrencias)** registrados en ese mismo tramo no son ruido habitual del arranque, sino errores provocados intencionadamente en el paso 2 del script al intentar abrir `FREEPDB1` en `READ WRITE` sin haberla cerrado previamente.

---

## Preguntas de comprobación

### Partes A-C · Rol operativo, parámetros y estados

**1. ¿Cuántos errores ORA- tenía tu alert log en 24 h en la Parte B y a qué se debían? ¿Por qué ese número no es una alarma por sí solo?**

Según `script/20261129T075834Z_01-turno.script.log`, en las últimas 24 horas constaban **21 errores `ORA-`**, desglosados mediante consulta auxiliar a `V$DIAG_ALERT_EXT`: **16 `ORA-00800`** (*Set Priority Failed* en `[LGWR]`/`[VKTM]`, ocurridos entre el 28/11 19:56 y el 29/11 07:40 porque Linux no permite elevar la prioridad de esos procesos en cada arranque del contenedor) y **5 errores de ensayos previos descartados** del 28/11 (20:10–20:18) sin impacto persistente (`ORA-65019` ×2, `ORA-01536` ×1, `ORA-00031` ×1 y `ORA-00000` ×1). Una cifra suelta no es una alarma porque requiere contexto frente a la línea base: 21 entra dentro de la normalidad esperada tras los reinicios y pruebas conocidas, mientras que triplicar ese valor sí indicaría anomalía.

**2. ¿A qué hora empieza y cuánto dura la ventana de mantenimiento de un miércoles en tu base? ¿Qué tareas automáticas corren en ella?**

En `spool/20261129T075852Z_01-automatizacion.spool.log`, la ventana del miércoles es **`WEDNESDAY_WINDOW`**, comienza a las **22:00** y dura **4 horas** (hasta las 02:00). En ella corren los 3 clientes de AutoTask habilitados (`ENABLED`) en `FREEPDB1`: `auto optimizer stats collection` (`ORA$AT_WGRP_OS`), `auto space advisor` (`ORA$AT_WGRP_SA`) y `sql tuning advisor` (`ORA$AT_WGRP_SQ`).

**3. Explica con tu salida de la Parte C la diferencia entre lo que mostraban V$SPPARAMETER y V$PARAMETER tras el SCOPE = SPFILE. ¿Qué habría pasado en el siguiente reinicio sin el RESET?**

En `script/20261129T084058Z_02-parametros.script.log` (paso 5), tras ejecutar `ALTER SYSTEM SET db_files=250 SCOPE=SPFILE`, **`V$SPPARAMETER` mostraba `250` (`ISSPECIFIED=TRUE`)** —el valor persistido en el archivo binario de arranque—, mientras que **`V$PARAMETER` seguía mostrando `200`** —el valor activo en memoria porque `db_files` es estático—. Sin el `RESET` posterior, existía un cambio pendiente de reinicio: en el siguiente arranque la instancia habría leído el SPFILE y habría subido con `db_files=250`.

**4. ¿Por qué RESET fue la vuelta atrás correcta para db_files y no lo habría sido para processes? Cita la línea de tu PFILE que lo demuestra.**

En `config/20261129T084100Z_02-init_desde_spfile.ora` **no existe ninguna línea para `db_files`**, por lo que no estaba fijado explícitamente en el SPFILE y `RESET` (que borra la entrada y restaura el valor por defecto) lo devolvió exactamente a su estado original (`ISSPECIFIED=FALSE` en `20261129T084058Z_02-parametros.script.log`, paso 6). En cambio, el mismo PFILE sí contiene la línea **`*.processes=200`**: aplicar `RESET` sobre `processes` eliminaría esa configuración y lo devolvería al valor por defecto de fábrica en lugar de `200`, por lo que la vuelta atrás correcta sería fijar de nuevo `200`.

**5. Tras el reinicio sin estado guardado, ¿qué error obtuvo C##OPS_RO y por qué la instancia decía «Database opened»?**

En `script/20261129T084601Z_02-estados-pdb.script.log` (paso 4), tras ejecutar `DISCARD STATE` y reiniciar, `C##OPS_RO` recibió **`ORA-01109: database not open`** al conectarse por el servicio `freepdb1`. El mensaje «Database opened» del arranque se refiere únicamente al contenedor raíz (`CDB$ROOT`), pero `FREEPDB1` quedó en estado **`MOUNTED`** al carecer de estado guardado; aunque el listener conocía el servicio `freepdb1` y entregó la conexión, la PDB no estaba abierta.

---

### Partes D-E · Servicios, sesiones y diccionario

**6. ¿Qué SID, SPID y evento tenía la sesión de la aplicación en tu ejecución? ¿Qué te dicen MODULE, ACTION y CLIENT_IDENTIFIER que no te diría USERNAME?**

Según `script/20261129T084946Z_03-sesiones.script.log`, la sesión tenía **`SID,SERIAL# = 63,49185`**, **`SPID = 6310`** (`oracleFREE (LOCAL=NO)`) y esperaba en el evento **`PL/SQL lock timer`**. Mientras que `USERNAME` solo muestra el usuario genérico de conexión compartido por toda la aplicación (`APP_ACADEMIA`), **`MODULE` (`matriculas`)** y **`ACTION` (`cierre-periodo`)** identifican qué componente y operación funcional se están ejecutando, y **`CLIENT_IDENTIFIER` (`ana.garcia@ucam`)** identifica al usuario final real detrás de la petición.

**7. Tras CANCEL SQL, ¿cuántas transacciones abiertas tenía la aplicación? ¿Y tras KILL SESSION? ¿En qué estado quedó la fila 101 y por qué?**

En `script/20261129T084946Z_03-sesiones.script.log`, tras `CANCEL SQL` la sesión recibió `ORA-01013` pero siguió viva manteniendo **1 transacción abierta** (`USED_UBLK=1`, `USED_UREC=1`). Tras `KILL SESSION IMMEDIATE`, quedaron **0 sesiones vivas** (`ORA-00031`, y la aplicación recibió `ORA-00028` y `ORA-03114`), y la fila del alumno 101 quedó en estado **`ACTIVO`** porque matar una sesión nunca confirma cambios: PMON realizó el `ROLLBACK` automático del `UPDATE` pendiente a `EGRESADO`.

**8. ¿Qué valor tiene common_user_prefix en tu imagen? ¿Qué implica para el nombre de una cuenta común?**

En `script/20261129T084945Z_03-cuenta-app.script.log`, el parámetro tiene el valor **`common_user_prefix = C##`**. Esto implica que cualquier cuenta común creada en el CDB debe comenzar obligatoriamente por el prefijo `C##` (como `C##OPS_RO`), mientras que los nombres sin ese prefijo (como `APP_ACADEMIA`) solo pueden existir como cuentas locales dentro de una PDB.

**9. Completa con tus cifras la tabla de las tres miradas (ALL_TABLES, DBA_USERS, CDB_USERS, V$DATAFILE) y explica una diferencia.**

Datos extraídos de `script/20261129T085118Z_04-tres-miradas.script.log`:

| Vista | C##OPS_RO en la raíz | C##OPS_RO en FREEPDB1 | APP_ACADEMIA |
|---|---|---|---|
| ALL_TABLES de ADMIN_ACADEMIA | 0 | 0 | **1** |
| DBA_USERS | 37 (los de la raíz) | 47 (los de la PDB) | ORA-00942 |
| CDB_USERS | con_id 1 = 37 · con_id 3 = 47 | solo con_id 3 = 47 | ORA-00942 |
| V$DATAFILE | 17 | 10 | ORA-00942 (V_$DATAFILE) |

**Explicación de una diferencia (`ALL_TABLES`):** Las vistas `ALL_*` muestran exclusivamente los objetos sobre los que el usuario tiene permisos efectivos de uso; `C##OPS_RO` posee un rol de lectura de catálogo pero ningún privilegio sobre los datos de negocio (devuelve `0`), mientras que `APP_ACADEMIA` tiene concedido acceso sobre `ACA_ESTUDIANTES` (devuelve `1`).

**10. Con tu salida de 04-deltas: ¿cuántas lecturas lógicas por recorrido y cuánto DB time costó la carga? ¿Qué indica la relación entre DB time y DB CPU?**

Según `script/20261129T085135Z_04-deltas.script.log`, la carga costó **`1.09 s` de DB time** (`0.39 s` de DB CPU y `1.08 s` de tiempo de reloj) y generó `53 671` lecturas lógicas totales, lo que equivale a **`5 367` lecturas lógicas por recorrido**. Al ser `DB time` (`1.09 s`) casi el triple que `DB CPU` (`0.39 s`), se deduce que unos **`0.7 s` se consumieron en esperas** —principalmente `User I/O` (`4.7 s` acumulados en `3 530` esperas desde el arranque)— debido a que la instancia llevaba solo 5 minutos levantada tras el reinicio de la Parte C y los bloques de `PEDIDO` no estaban en la *buffer cache*.

---

### Partes F-G · Espacio y acceso

**11. Da las tres medidas (asignado, libre, máximo) de TBS_ACADEMIA_HIST antes de la carga y explica cuál usarías para alertar.**

En `script/20261129T085343Z_05-almacenamiento.script.log`, antes de la carga `TBS_ACADEMIA_HIST` presentaba: **asignado `10 MB`**, **libre `3.9 MB`** y **máximo `40 MB`** (`776` bloques usados de `5 120`, es decir, **`15.16 %` sobre el máximo**). Para alertar se debe utilizar siempre el **porcentaje respecto al tamaño máximo** (`DBA_TABLESPACE_USAGE_METRICS`), porque medir sobre el espacio libre asignado actualmente ignora la capacidad de crecimiento automático (`AUTOEXTEND` hasta `40 MB`) y provocaría falsas alarmas tempranas.

**12. ¿Quién insertó y quién «pagó» en el ORA-01950? ¿Por qué ampliar el tablespace no habría resuelto el ORA-01536?**

En `script/20261129T085343Z_05-almacenamiento.script.log`, la sentencia `INSERT` la ejecutó **`SYS`**, pero el espacio lo «pagó» **`CARGA_HIST`** (propietario de la tabla `REGISTRO` cuya creación diferida de segmento disparó el `ORA-01950` al no tener cuota). Tras asignarle `2 MB` (`2 097 152` bytes / `256` bloques), al insertar `5 000` filas saltó `ORA-01536`: ampliar el tablespace no lo habría resuelto porque al tablespace aún le sobraba espacio hasta su máximo de `40 MB`, y el límite alcanzado era la cuota individual del usuario `CARGA_HIST`.

**13. ¿Cuánto tiempo estuvo suspendida la carga reanudable y qué evidencia de ello dejó Oracle en el alert log?**

En `script/20261129T085351Z_05-resumable.script.log` (y consulta auxiliar a `V$DIAG_ALERT_EXT`), la sesión reanudable `'carga-historico'` estuvo suspendida **unos `14 segundos`** (desde las `08:53:51.714` hasta las `08:54:05.725`, completando las `20 000` filas en `18 s` totales tras ampliar la cuota a `30M`). En el *alert log* dejó registrados los mensajes explícitos de suspensión y reanudación: `statement in resumable session 'carga-historico' was suspended due to` (causado por `ORA-01536`) y `was resumed`.

**14. Antes y después del SHRINK: filas, bloques y cuota consumida. ¿Por qué un DELETE no devolvió el espacio?**

Según `script/20261129T085409Z_05-hwm-shrink.script.log`:

* **Antes del `DELETE`:** `20 000` filas, `2 944` bloques, **`23 MB`** de cuota consumida.
* **Tras el `DELETE` (`18 000` borradas):** `2 000` filas, `2 944` bloques, **`23 MB`** de cuota consumida.
* **Tras `SHRINK SPACE`:** `2 000` filas, **`304` bloques**, **`2.4 MB`** de cuota consumida.

El `DELETE` vacía los registros lógicos dentro de los bloques, pero mantiene todos los bloques asignados al segmento por debajo de la marca de agua alta (**HWM**); solo `SHRINK SPACE` (previo `ENABLE ROW MOVEMENT`) reubica las filas, baja la HWM y libera los bloques al tablespace.

**15. ¿Qué valores tenía tu perfil DEFAULT? Justifica dos de los límites de PRF_PERSONAS para una persona de secretaría.**

En `script/20261129T085648Z_06-gobierno-acceso.script.log`, el perfil `DEFAULT` tenía: `FAILED_LOGIN_ATTEMPTS = 10`, `INACTIVE_ACCOUNT_TIME = 365`, `PASSWORD_GRACE_TIME = 7`, `PASSWORD_LIFE_TIME = 180`, `PASSWORD_LOCK_TIME = 1`, `PASSWORD_REUSE_MAX = UNLIMITED`, `PASSWORD_REUSE_TIME = UNLIMITED`, `PASSWORD_ROLLOVER_TIME = 0` y `PASSWORD_VERIFY_FUNCTION = NULL`. Para una persona de secretaría en `PRF_PERSONAS` se justifican:

1. **`FAILED_LOGIN_ATTEMPTS = 3` (frente a `10`):** Mitiga ataques de fuerza bruta o adivinación de contraseñas sobre puestos administrativos con acceso a datos personales.
2. **`PASSWORD_VERIFY_FUNCTION = ora12c_verify_function` (frente a `NULL`):** Impide contraseñas triviales o cortas (como comprobamos con el error `ORA-28003` / `ORA-20000` al exigir al menos 8 caracteres), protegiendo datos sensibles académicos.

**16. ¿Por qué Ana pudo leer ACA_MATRICULAS si nadie se la concedió por nombre? ¿Qué error obtuvo al cambiar el nombre de un alumno?**

En `script/20261129T085649Z_06-probar-acceso.script.log`, `ANA_GARCIA` leyó las **`60 000` filas** de `ACA_MATRICULAS` porque tiene activo `ROL_LECTURA_ACADEMIA`, al que se le concedió el privilegio de esquema `SELECT ANY TABLE` sobre `ADMIN_ACADEMIA`, cubriendo todas sus tablas presentes y futuras sin necesidad de permisos individuales por objeto. Al intentar modificar la columna `NOMBRES` de `ACA_ESTUDIANTES`, recibió **`ORA-41900: missing UPDATE privilege on "ADMIN_ACADEMIA"."ACA_ESTUDIANTES"`**, ya que su permiso de actualización está restringido exclusivamente a la columna `ESTADO`.

---

### Partes H-I · Objetos, diagnóstico y guardia

**17. ¿Qué objetos se invalidaron en cada uno de los tres cambios de columna y por qué no se invalidó nada con la columna nueva?**

Según `script/20261129T085847Z_07-objetos.script.log`:

1. **`ADD telefono` (columna nueva):** No se invalidó ningún objeto (`F_TOTAL_ACTIVOS_LAB6`, `V_ACTIVOS_LAB6` y `V_CONTACTO_LAB6` siguieron `VALID`).
2. **`MODIFY email_institucional`:** Se invalidó únicamente **`V_CONTACTO_LAB6`** (`INVALID`), que referencia esa columna.
3. **`MODIFY nombres`:** Se invalidaron **`V_ACTIVOS_LAB6`**, **`F_TOTAL_ACTIVOS_LAB6`** (que depende de esa vista) y se mantuvo `INVALID` `V_CONTACTO_LAB6`.

No se invalidó nada al añadir `telefono` gracias a la **dependencia de grano fino** (*fine-grained dependency*): Oracle rastrea las dependencias a nivel de columna y no de tabla completa, por lo que añadir una columna que ningún objeto dependiente utiliza mantiene intacta su validez.

**18. Según tus advisors, ¿mejoraría el DB time duplicar la SGA? ¿Y por debajo de qué tamaño la PGA tendría sobreasignaciones?**

En `spool/20261129T085856Z_07-memoria.spool.log`, el advisor de SGA (`1 152` a `3 072 MB`, factor `0.75` a `2`) mantiene **`ESTD_DB_TIME_FACTOR = 1`** y `31 035` lecturas físicas en todas las filas, por lo que **duplicar la SGA no mejoraría el DB time**. En el advisor de PGA, con `384 MB` (`0.75`) el *hit* es del `100 %` y `overalloc = 0`, mientras que con `256 MB` (`0.5`) y `128 MB` (`0.25`) cae al `62 %` con `5` sobreasignaciones; por tanto, **por debajo de `384 MB` (`256 MB` o menos)** habría sobreasignaciones.

**19. ¿Cuántas lecturas lógicas necesitó la consulta de la aplicación según la traza (o tkprof)? ¿Qué línea de la traza lo dice?**

En `script/20261129T085902Z_07-adr-trazas.script.log` (sesión `176,1343`, archivo `FREE_ora_7259_lab6_app.trc`), la consulta necesitó **`247` lecturas lógicas** (`query = 247` en `tkprof` para `1` fila). Lo indica directamente la línea de cursor: **`FETCH #…:c=3215,e=3008,p=0,cr=247,…,r=1`** (donde `cr=247` refleja los bloques leídos en modo consistente).

**20. Para cada incidente de la guardia: evidencia clave, intervención y validación (una línea por cada uno).**

* **INC-601:** Evidencia clave en `…090146Z_08-diagnostico` (SID `219,56960` esperando `enq: TX - row lock contention` bloqueado por SID `176,18528` ocioso en `PL/SQL lock timer` con 1 registro de undo); intervención en `…090206Z_08-inc601-intervencion` (`ALTER SYSTEM KILL SESSION '176,18528' IMMEDIATE;`); validación en `…090215Z_08-inc601-validacion` (`0` esperas y alumno `101 = ACTIVO`).
* **INC-602:** Evidencia clave en `…090235Z_08-diagnostico` y `…090238Z_08-inc602-lsnrctl` (`academia_app NO` activo y ausente del listener con `ORA-12514` tras parada a las `09:02:28`); intervención en `…090256Z_08-inc602-intervencion` (`DBMS_SERVICE.START_SERVICE('academia_app')` y `SAVE STATE` en `FREEPDB1`); validación en `…090259Z_08-inc602-validacion` (`Service "academia_app" READY`, conexión exitosa y `17 600` estudiantes leídos).
* **INC-603:** Evidencia clave en `…090325Z_08-diagnostico` (`APP_ACADEMIA` con `ACCOUNT_STATUS = LOCKED` manual bajo perfil `DEFAULT` provocando `ORA-28000`); intervención en `…090345Z_08-inc603-intervencion` (`ALTER USER app_academia ACCOUNT UNLOCK;` en `FREEPDB1`); validación en `…090346Z_08-inc603-validacion` (conexión correcta con `ROL_APP_ACADEMIA`, `17 600` filas leídas y `1 row updated`).

---

## Preguntas tipo examen de las Partes

| Pregunta | Respuesta | Dónde lo comprobé |
|---|---|---|
| B1 | Los umbrales de alerta MMON de `TBS_ACADEMIA` estaban en `NONE` (sin aviso configurado al llenarse) | Parte B (`spool/20261129T075852Z_01-automatizacion.spool.log`, sección 3) |
| C1 | Un parámetro estático (`db_files`) solo acepta `SCOPE=SPFILE` (con `SCOPE=MEMORY` devuelve `ORA-02095`) | Parte C.1 (`script/20261129T084058Z_02-parametros.script.log`, pasos 4 y 5) |
| C2 | Ejecutar `ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE` con la PDB abierta hizo que abriera sola tras reiniciar | Parte C.2 (`script/20261129T084601Z_02-estados-pdb.script.log`, pasos 4 y 5) |
| D1 | `CANCEL SQL` (`ORA-01013`) cancela la sentencia actual pero conserva la sesión y su transacción abierta (`1`), mientras que `KILL SESSION IMMEDIATE` destruye la sesión y deshace la transacción (`0`) | Parte D.3 (`script/20261129T084946Z_03-sesiones.script.log`, pasos 4 y 5) |
| E1 | Consultando `CDB_USERS` conectado dentro de `FREEPDB1`, `C##OPS_RO` solo ve los `47` usuarios de esa PDB (`con_id = 3`), no los de `CDB$ROOT` | Parte E.1 (`script/20261129T085118Z_04-tres-miradas.script.log`, mirada 2) |
| F1 | La cuota se exige al propietario del segmento (`CARGA_HIST`, con `0` inicial dando `ORA-01950` y luego `2 MB` dando `ORA-01536`), no a `SYS` que ejecutó el `INSERT` | Parte F.1 (`script/20261129T085343Z_05-almacenamiento.script.log`, paso 5) |
| G1 | Al revocar a `U6_A`, el privilegio de objeto `SELECT ON ACA_ASIGNATURAS` concedido a `U6_B` cae en cascada (`0` filas restantes) | Parte G.3 (`script/20261129T085702Z_06-cascada.script.log`) |
| G2 | `ANA_GARCIA` lee `ACA_MATRICULAS` (`60 000` filas) mediante el privilegio de esquema `SELECT ANY TABLE` sobre `ADMIN_ACADEMIA` otorgado a `ROL_LECTURA_ACADEMIA` | Parte G.2 (`script/20261129T085649Z_06-probar-acceso.script.log`) |
| H1 | Tras mover la tabla (`MOVE`), el índice `IX_EST_LAB6_ESTADO` quedó `UNUSABLE` y se recuperó a `VALID` mediante `REBUILD ONLINE` | Parte H.1 (`script/20261129T085847Z_07-objetos.script.log`, paso 7) |

---

## Simulacro 1Z0-182

| Pregunta | Respuesta | Parte donde lo comprobé |
|---|---|---|
| S1 | El proceso en segundo plano **MMON** (*Manageability Monitor*) evalúa los umbrales y genera las alertas de espacio de tablespaces | Parte B (`spool/20261129T075852Z_01-automatizacion.spool.log` y recuadro 1Z0-182) |
| S2 | Un parámetro con `ISSYS_MODIFIABLE = DEFERRED` (`sort_area_size`) solo aplica a las sesiones nuevas y exige incluir la palabra clave `DEFERRED` en `ALTER SYSTEM` (si no, `ORA-02096`) | Parte C.1 (`script/20261129T084058Z_02-parametros.script.log`, paso 3) |
| S3 | `CREATE PFILE FROM MEMORY` (`125` líneas) incluye los valores dinámicos ajustados por Oracle (`FREE.__db_cache_size`, etc.), a diferencia de `FROM SPFILE` (`34` líneas) | Parte C.1 (`config/20261129T084100Z_02-init_desde_memoria.ora` vs `init_desde_spfile.ora`) |
| S4 | Intentar `ALTER PLUGGABLE DATABASE FREEPDB1 OPEN READ WRITE` estando abierta en `READ ONLY` sin cerrarla da `ORA-65019`; requiere cerrarla antes o usar `OPEN READ WRITE FORCE` | Parte C.2 (`script/20261129T084601Z_02-estados-pdb.script.log`, paso 2) |
| S5 | El estado persistido de apertura de las PDB se consulta en la vista **`CDB_PDB_SAVED_STATES`** (`DBA_PDB_SAVED_STATES`) | Parte C.2 (`script/20261129T084601Z_02-estados-pdb.script.log`) |
| S6 | En modo `RESTRICTED` (`RES=YES`), un usuario sin el privilegio `RESTRICTED SESSION` (`C##OPS_RO`) recibe **`ORA-01035`** al conectar | Parte C.2 (`script/20261129T084601Z_02-estados-pdb.script.log`, paso 3) |
| S7 | Los servicios de base de datos se crean, inician y detienen mediante el paquete **`DBMS_SERVICE`** (`CREATE_SERVICE`, `START_SERVICE`) | Parte D.1 (`script/20261129T084944Z_03-servicio.script.log`) |
| S8 | La relación entre una sesión (`V$SESSION`) y su proceso de sistema operativo (`V$PROCESS`) se realiza con **`p.addr = s.paddr`** | Parte D.3 (`script/20261129T084946Z_03-sesiones.script.log`) |
| S9 | `ALTER SYSTEM CANCEL SQL` interrumpe la ejecución en curso enviando **`ORA-01013`** sin desconectar la sesión ni hacer `ROLLBACK` de la transacción | Parte D.3 (`script/20261129T084946Z_03-sesiones.script.log`, paso 4) |
| S10 | Conectado con privilegio **`SYSOPER`** (`AS SYSOPER`), el usuario efectivo en la sesión es **`PUBLIC`** y no tiene acceso a `DBA_USERS` (`ORA-00942`) | Parte D.3 (`script/20261129T084946Z_03-sesiones.script.log`, paso 6) |
| S11 | Las métricas de tasa en tiempo real de una PDB (como `AAS` o `Database Time` en `cs/s`) se consultan en **`V$CON_SYSMETRIC`** | Parte E.3 (`script/20261129T085135Z_04-deltas.script.log`, paso 1) |
| S12 | **`DB time`** es el tiempo total empleado por las sesiones de usuario activas en llamadas a la base de datos (suma de tiempo de CPU + tiempo de esperas no ociosas) | Parte E.3 (`script/20261129T085135Z_04-deltas.script.log` y recuadro 1Z0-182) |
| S13 | Aunque `SYS` ejecute un `INSERT`, la cuota de tablespace se comprueba contra el dueño del objeto (`CARGA_HIST`), lanzando **`ORA-01950`** si carece de cuota | Parte F.1 (`script/20261129T085343Z_05-almacenamiento.script.log`) |
| S14 | Asignar cuota sobre un tablespace temporal (`TEMP`) falla con **`ORA-30041`** (ni los tablespaces temporales ni los de `UNDO` admiten cuotas de usuario) | Parte F.1 (`script/20261129T085343Z_05-almacenamiento.script.log`) |
| S15 | Una sentencia reanudable sin espacio pasa a estado **`SUSPENDED`**, visible en la vista **`DBA_RESUMABLE`** (y en `V$SESSION` con espera `statement suspended, wait error to be cleared`) | Parte F.2 (`script/20261129T085351Z_05-resumable.script.log`) |
| S16 | Antes de ejecutar `ALTER TABLE ... SHRINK SPACE` es obligatorio habilitar el movimiento de filas con **`ALTER TABLE ... ENABLE ROW MOVEMENT`** porque cambian los `ROWID` | Parte F.3 (`script/20261129T085409Z_05-hwm-shrink.script.log`) |
| S17 | Tras superar `FAILED_LOGIN_ATTEMPTS` (`3` fallos), el estado de la cuenta en `DBA_USERS` pasa a **`LOCKED(TIMED)`** y los intentos posteriores devuelven `ORA-28000` | Parte G.2 (`script/20261129T085649Z_06-probar-acceso.script.log`) |
| S18 | Revocar un privilegio de sistema (`CREATE SESSION`) otorgado con `WITH ADMIN OPTION` **no se propaga en cascada** (`U6_B` lo conserva) | Parte G.3 (`script/20261129T085702Z_06-cascada.script.log`) |
| S19 | Un movimiento de tabla (`ALTER TABLE ... MOVE`) invalida los índices asociados dejándolos en estado **`UNUSABLE`**, por lo que requieren **`ALTER INDEX ... REBUILD [ONLINE]`** | Parte H.1 (`script/20261129T085847Z_07-objetos.script.log`, paso 7) |
| S20 | La traza SQL de una sesión concreta se activa y desactiva mediante el paquete **`DBMS_MONITOR`** (`SESSION_TRACE_ENABLE` / `SESSION_TRACE_DISABLE`) | Parte H.4 (`script/20261129T085902Z_07-adr-trazas.script.log`, paso 5) |
| S21 | El directorio raíz del repositorio de diagnóstico ADR se define mediante el parámetro de inicialización **`DIAGNOSTIC_DEST`** (reflejado como `ADR Base` en `V$DIAG_INFO`) | Parte H.4 (`script/20261129T085902Z_07-adr-trazas.script.log`) |
| S22 | Ante un bloqueo de fila (`enq: TX - row lock contention`), lo primero que se comprueba es la cadena de bloqueo en `V$SESSION` (`BLOCKING_SESSION`, `EVENT`, `STATE`) y `V$LOCK` para verificar si el bloqueador está ocioso (`Idle`) y qué transacción retiene en `V$TRANSACTION` | Parte I (`script/20261129T090146Z_08-diagnostico`, secciones 1-4) |