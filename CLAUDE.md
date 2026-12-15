# SwordVoice Academy

Landing de SwordVoice en evolución a app de mentorías (roadmap: `docs/roadmap/`). Next.js 15 App Router + React 19 + TypeScript + Tailwind, desplegado en Cloudflare con OpenNext.

## Comandos
- `pnpm dev` — servidor local
- `pnpm lint` — ESLint (incluye las reglas de arquitectura)
- `pnpm typecheck` — `tsc --noEmit`
- `pnpm test` — Vitest
- `pnpm build` — build de Next
- `pnpm deploy` — build + deploy a Cloudflare

## Reglas
Toda implementación sigue `docs/architecture/conventions.md`. Ejemplos canónicos: `src/features/paths` (de schema a componente con React Query) y `src/app/(auth)` (rutas: layout + pages que componen, §4.8). Las reglas por ruta de archivo viven en `.claude/rules/`.

## Flujo con agentes
La sesión principal orquesta; los subagentes `developer` y `tester` (modelo Haiku, en `.claude/agents/`) ejecutan.
1. Dividir el trabajo en tareas pequeñas (una feature o capa), cada una con archivos objetivo y criterios de aceptación.
2. Invocar `developer`; revisar su diff contra conventions.md.
3. Invocar `tester` con el reporte del developer.
4. Si hay fallos, devolver la tarea al developer con el error exacto. Máximo 2 iteraciones; después la resuelve la sesión principal o se consulta al usuario.
5. Commit al cerrar cada tarea (lint, typecheck, test y build en verde).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
## Trabajo nocturno (Claude en la nube)

Un agente programado (repo `ilemarandrade/claude-ops`) implementa de noche los issues con `claude:ready`, cada uno en su rama `<type>/<issue>-<slug>` y con un PR que lo cierra. Nunca hace merge ni push a `main`.

- Verificación antes de abrir el PR: `pnpm lint`, `pnpm typecheck`, `pnpm test` y `pnpm build`.
- Commits: Conventional Commits + gitmoji, `tipo: :emoji: descripción corta` (p. ej. `feat: :sparkles: ...`, `fix: :bug: ...`).
