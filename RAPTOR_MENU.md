╔══════════════════════════════════════════════════════════════════════════╗
║                        RAPTOR — MENÚ DE COMANDOS                         ║
║       Recursive Autonomous Penetration Testing & Observation Robot       ║
╚══════════════════════════════════════════════════════════════════════════╝

▌ ANÁLISIS Y DESCUBRIMIENTO ────────────────────────────────────────────────

  /agentic        Workflow autónomo completo (escaneo → validación → exploit
                  → patch). Es el "modo automático" — útil cuando quieres
                  que RAPTOR analice un repo de principio a fin sin
                  intervención. Puede combinarse con --understand y
                  --validate, y con varios modelos en paralelo.

  /scan           Análisis estático con Semgrep (+ CodeQL opcional).
                  Encuentra vulnerabilidades por patrones. Rápido. Punto
                  de partida típico antes de validar.

  /codeql         Análisis profundo solo con CodeQL + pre-screening SMT
                  (Z3) de dataflow. Más lento pero descubre cosas que
                  Semgrep pasa por alto. Bueno para C/C++/Java/Python.

  /understand     Comprensión de código adversarial. Tres modos:
                    --map     Mapea entry points, trust boundaries, sinks
                    --trace   Sigue un dataflow source → sink completo
                    --hunt    Busca todas las variantes de un patrón
                  Crea contexto que /validate consume automáticamente.

  /fuzz           Fuzzing de binarios con AFL++. Para targets C/C++.
                  Genera crashes que /crash-analysis puede analizar.

  /web            Escaneo de aplicaciones web. Estado: alpha/stub.

▌ VALIDACIÓN Y EXPLOTACIÓN ─────────────────────────────────────────────────

  /validate       Pipeline de validación de explotabilidad multi-etapa
                  (Stages 0 → A → B → C → D → E → F → 1). Decide si un
                  hallazgo es real, alcanzable y explotable. Las etapas
                  con letra son razonamiento LLM; las numéricas son
                  mecánicas (parseo, deduplicación, etc.).

  /exploit        Genera código de prueba de concepto (PoC) para un
                  hallazgo confirmado. Estado: beta.

  /patch          Genera parches seguros para vulnerabilidades
                  confirmadas. Estado: beta.

▌ ANÁLISIS FORENSE Y CRASH ─────────────────────────────────────────────────

  /crash-analysis Análisis autónomo de causa raíz de crashes C/C++
                  usando rr (record-replay determinista), gcov y
                  function tracing. Uso: /crash-analysis <bug-url> <repo>

  /oss-forensics  Investigación forense de repos públicos en GitHub
                  con evidencia de GH Archive (BigQuery), GitHub API,
                  Wayback Machine y git local. Requiere
                  GOOGLE_APPLICATION_CREDENTIALS para BigQuery.

▌ ORGANIZACIÓN Y REPORTES ──────────────────────────────────────────────────

  /project        Workspaces con nombre que agrupan runs y consolidan
                  hallazgos a través del tiempo. Subcomandos:
                    create / use / status / coverage / findings /
                    diff / merge / report / clean / export / none
                  Sin proyecto activo, cada run va a out/<timestamp>/.
                  Con proyecto, todo se acumula en out/<proyecto>/.

  /diagram        Genera mapas Mermaid (flowcharts) a partir del JSON
                  de /understand y /validate. Visualiza flujos, árboles
                  de ataque y rutas de explotación. WIP pero útil para
                  ver relaciones de un vistazo.

  /scorecard      Inspecciona la fiabilidad de cada modelo LLM por clase
                  de decisión. Pregunta cosas como "¿qué modelo es bueno
                  detectando false positives en CWE-89?" — la scorecard
                  acumula evidencia entre proyectos.

▌ META Y UTILIDADES ────────────────────────────────────────────────────────

  /create-skill   Guarda un enfoque/metodología como skill reutilizable.
                  Estado: alpha.

  /commands       Lista completa de comandos (incluye los menos usados).

▌ FLUJO TÍPICO DE TRABAJO ──────────────────────────────────────────────────

  1. /project create miapp --target /ruta/al/codigo
     /project use miapp

  2. /understand --map                # mapea superficie de ataque
     /scan                            # encuentra hallazgos rápido

  3. /agentic                         # validación + exploits + parches
     # o paso a paso:
     /validate                        # valida los hallazgos del scan
     /exploit                         # genera PoCs para los confirmados
     /patch                           # genera parches

  4. /project findings                # revisa todo en un solo lugar
     /project report                  # reporte mergeado
     /diagram out/<dir>               # diagramas visuales

▌ CONFIGURACIÓN DE MODELOS LLM ─────────────────────────────────────────────

  La capa de orquestación es Claude Code (siempre).
  La capa de análisis acepta múltiples proveedores en
  ~/.config/raptor/models.json o vía variables de entorno:

    ANTHROPIC_API_KEY    OPENAI_API_KEY    GEMINI_API_KEY
    MISTRAL_API_KEY      OLLAMA_HOST

  Roles disponibles: analysis · code · consensus · aggregate · fallback

  Tope de gasto:  export RAPTOR_MAX_COST=5.00

▌ ARCHIVOS Y CARPETAS CLAVE ────────────────────────────────────────────────

  CLAUDE.md                      Bootstrap, ruteo, reglas de seguridad
  .claude/commands/              Definición de cada slash command
  .claude/skills/                Metodologías que se cargan on-demand
  .claude/agents/                Sub-agentes especialistas
  tiers/                         Personas expertas, recovery guides
  out/                           Resultados de runs (sin proyecto)
  out/<proyecto>/                Resultados de un proyecto activo

────────────────────────────────────────────────────────────────────────────
 Tip: escribe /commands para ver TODOS los comandos disponibles
 Docs: README.md  ·  CLAUDE_CODE_QUICKSTART.md  ·  DEPENDENCIES.md
────────────────────────────────────────────────────────────────────────────
