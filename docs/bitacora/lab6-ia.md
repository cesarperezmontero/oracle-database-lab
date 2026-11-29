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
