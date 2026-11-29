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
