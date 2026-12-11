---
marp: true
lang: es
title: OpenCode — El agente open source
paginate: true
size: 16:9
style: |
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&family=Fira+Code&display=swap');
  :root { --f5: #FF4700; --coral: #FFA37F; --negro: #020100; --gris: #9C9C9C; }
  section { font-family: 'Poppins', sans-serif; color: var(--negro); background: #FFFFFF; font-size: 24px; padding: 50px 60px; }
  h1, h2 { color: var(--negro); font-weight: 700; }
  h2 { border-bottom: 3px solid var(--f5); padding-bottom: 8px; }
  h3 { color: var(--f5); font-weight: 600; margin-bottom: 4px; }
  strong { color: var(--f5); }
  a { color: var(--f5); }
  code, pre { font-family: 'Fira Code', monospace; }
  pre { background: #1E1E1E; color: #F5F5F5; border-radius: 8px; font-size: 18px; }
  pre code, pre code span { color: #F5F5F5 !important; }
  pre .hljs-string, pre .hljs-attr, pre .hljs-keyword, pre .hljs-title { color: #FFA37F !important; }
  pre .hljs-comment, pre .hljs-meta { color: #9C9C9C !important; }
  table { font-size: 20px; }
  th { background: var(--f5); color: #FFFFFF; }
  blockquote { border-left: 4px solid var(--f5); background: #FFF1EB; padding: 10px 18px; color: var(--negro); font-size: 21px; }
  section.lead { background: var(--f5); color: #FFFFFF; }
  section.lead h1, section.lead h2 { color: #FFFFFF; border: none; }
  section.lead strong, section.lead a { color: #FFFFFF; }
  section.portada h1 { color: var(--f5); font-size: 90px; margin-bottom: 0; }
  section.portada p { color: var(--coral); font-size: 32px; }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
  .cols3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 24px; font-size: 20px; }
  section::after { color: var(--gris); }
---

<!-- _class: portada -->
<!-- _paginate: false -->

# OpenCode

El agente open source

---

## Índice

<div class="cols">
<div>

1. ¿Qué es OpenCode?
2. Instalación y setup
3. Primeros pasos
4. Arquitectura del agente
5. Contexto
6. **Práctica: Contexto**

</div>
<div>

7. Tools
8. **Práctica: Tools**
9. Extensiones
10. **Práctica: Agente personalizado**
11. Consejo práctico
12. Recursos y próximos pasos

</div>
</div>

---

## ¿Qué es OpenCode?

> OpenCode no es "otro IDE". El agente razona, ejecuta herramientas, edita archivos e itera hasta resolver la tarea: tú describes el objetivo y revisas el resultado.

**Tú describes** → Agente planifica → Agente edita → Agente ejecuta → Agente corrige → **Tú revisas**

<div class="cols3">
<div>

### Open source
Inspecciona y adapta el código a tus necesidades.

</div>
<div>

### Model-agnostic
Claude, GPT, Gemini, Llama… No dependas de ninguno.

</div>
<div>

### Extensible
MCP, plugins, skills, subagentes.

</div>
</div>

---

## Instalación y primer setup

<div class="cols">
<div>

### 1. Instalar OpenCode

- **IDE AI-first (Desktop):** app nativa recomendada — [opencode.ai/download](https://opencode.ai/download)
- **VS Code Extension:** chat integrado en el editor — ID `sst-dev.opencode`
- **TUI (Terminal UI):** directo desde la terminal; más control, más potencia

</div>
<div>

### 2. Elegir modelo

Lo más fácil es empezar con los modelos por defecto de **OpenCode Zen**, pero hay más opciones:

- **API remota de pago:** Anthropic, OpenAI, Gemini, etc.
- **Gratuitas (por tiempo limitado):** [Hugging Face](https://huggingface.co/), [NVIDIA](https://build.nvidia.com/explore/discover), [Groq](https://groq.com/), [OpenRouter](https://openrouter.ai/)
- **Ollama local:** con 32 GB de RAM → modelos de 24–32B. Privacidad total, sin coste.

```bash
ollama launch opencode
```

</div>
</div>

---

## Primeros pasos

<div class="cols">
<div>

### Modos de agente (Tab para cambiar)

| Modo | Qué hace |
|---|---|
| **Plan** | Piensa antes de actuar, sin editar archivos |
| **Build** | Edita archivos y ejecuta herramientas |

### Básicos

| Comando | Qué hace |
|---|---|
| `/init` | Genera AGENTS.md del proyecto |
| `Ctrl+P` | Muestra los comandos disponibles |
| `/session` | Vuelve a una sesión anterior |
| `/new` · `/exit` | Nueva sesión limpia o salir |

</div>
<div>

### Comandos personalizados

Archivos `.md` que invocas manualmente con `/nombre`. Se guardan en `~/.config/opencode/commands/` o en el proyecto. [Más info](https://opencode.ai/docs/commands)

```markdown
# commands/summarize.md
---
description: Resume el proyecto
---
Give me a brief overview of this project.
What is it for and what are the main files?
```

### Archivo de configuración

Global: `~/.config/opencode/opencode.json` · Proyecto: `opencode.json`

```json
{ "$schema": "https://opencode.ai/config.json",
  "default_agent": "plan" }
```

</div>
</div>

---

## Arquitectura del agente

**Goal** (lo que pides) → **Context** (lo que sabe) → **Model** (LLM elegido) → **Tools** (lo que puede) → **Actions** (edita, ejecuta) → **Result** (tú revisas)

> La calidad de un agente depende menos del modelo de lo que parece. Depende principalmente del **contexto que tiene y las herramientas que puede usar**.

<div class="cols3">
<div>

### Contexto
Todo lo que el agente lee para responder.

</div>
<div>

### Tools
Todo lo que puede ejecutar. Capacidades.

</div>
<div>

### Extensiones
Cómo ampliar y personalizar la arquitectura.

</div>
</div>

---

## Contexto — lo que el agente sabe

<div class="cols">
<div>

- **Prompt:** lo que preguntas. En inglés, con rol y contexto estructurado.
- **AGENTS.md:** instrucciones persistentes del proyecto. Se inicia con `/init`.
- **Skills:** mejores prácticas reutilizables que se cargan bajo demanda. Si existe la skill `python-fastapi`, el agente la detecta y la usa.
- **Archivos:** código, documentación e historial de git del proyecto.
- **Sesión:** historial de la conversación, etc.

</div>
<div>

> **Pregunta clave:** ¿esto aporta conocimiento al agente? → **Contexto**

```text
my-skill/
├── SKILL.md   ← requerido
├── scripts/
└── assets/
```

</div>
</div>

---

<!-- _class: lead -->

## Práctica 1 — Contexto

Crea tu AGENTS.md, tu primera skill y compacta tu contexto

---

## Práctica 1 — Contexto

**01 · Inicializa el proyecto.** AGENTS.md se incluye automáticamente en cada sesión.

```bash
/init
# OpenCode genera un AGENTS.md con el contexto del repo
```

**02 · Descarga y utiliza una skill.** Prueba "crea un componente" y pide que lo revise según la skill: el agente la cargará.

```bash
# instala y descarga
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices
```

**03 · Compacta el contexto cuando se llene.** Usa `/session` para volver a sesiones anteriores y revisar el contexto.

```bash
/compact   # resume tokens y continúa
/new       # nueva sesión si necesitas empezar limpio
```

---

## Tools — lo que el agente puede hacer

<div class="cols">
<div>

### Built-in

| Tool | Capacidad |
|---|---|
| Filesystem | Leer, escribir, buscar |
| Terminal | Ejecutar comandos |
| Git | Historial, commits, ramas |
| Web | Fetch de páginas y APIs |

> **Pregunta clave:** ¿esto permite hacer algo? → **Tool**
> Capacidad atómica (ej.: buscar información actualizada).

</div>
<div>

### MCP — Model Context Protocol

Cualquier API, base de datos o servicio puede convertirse en herramienta del agente.

```json
"mcp": {
  "context7": {
    "type": "remote",
    "url": "https://mcp.context7.com/mcp",
    "headers": { "API_KEY": "..." }
  }
}
```

</div>
</div>

---

<!-- _class: lead -->

## Práctica 2 — Tools y MCP

Conecta Context7 y úsalo en una consulta real

---

## Práctica 2 — Tools y MCP

**01 · Instala y configura Context7.** Da al agente la documentación actualizada de React, Next.js, etc.

```bash
npx ctx7@latest setup
# Añade el MCP a tu config de OpenCode automáticamente (global)
```

**02 · Úsalo en tu prompt o añádelo en el agente.** También funciona solo: el AGENTS.md indica al agente cuándo usarlo.

```text
Crea un middleware de Next.js con JWT use context7
```

**03 · Haz una pregunta y que revise la documentación.** Context7 controla la fuente de conocimiento del LLM sobre una tecnología concreta.

```text
Show me how to create nested routes using React Router v5.
Show me how to create nested routes using React Router v7.
```

---

## Extensiones — personalizar la arquitectura

<div class="cols3">
<div>

### Plugins
Mecanismo de extensión del propio OpenCode. **Cuándo:** el agente debe reaccionar a eventos o tener una herramienta nueva.

JS/TS con Bun · se suscriben a eventos · añaden tools

```js
// .opencode/plugins/lint.ts
export const Lint = async
 ({ $ }) => ({ event:
  async ({ event: e }) => {
  if (e.type==='file.edited')
   await $`npm run lint`
 }})
```

</div>
<div>

### Hooks
Función de un plugin que se dispara en un evento del ciclo de vida. **Cuándo:** una validación que se ejecute siempre, sin depender del LLM.

Deterministas · no dependen del modelo · viven en un plugin

```js
// Dentro de un plugin
return {
 "tool.execute.before":
  async (input, output) =>
   validate(input.tool)
}
```

</div>
<div>

### Agentes y subagentes
Configuración alternativa del agente, con su propio modelo y prompt/rol. **Cuándo:** una tarea necesita otro modelo, permisos o foco.

Especializados · se invocan con `@nombre` · modelo y permisos propios

```json
// opencode.json
"agent": {
 "reviewer": {
  "mode": "subagent",
  "permission":
   {"edit":"deny"} } }
```

</div>
</div>

---

<!-- _class: lead -->

## Práctica 3 — Agente personalizado

Crea un subagente personalizado

---

## Práctica 3 — Agente personalizado

**01 · Crea un agente personalizado para revisar código.** Optimiza el uso de los modelos para tareas específicas.

```jsonc
"code-reviewer": {
  "description": "Reviews code for best practices and potential issues",
  // "mode": "primary",
  "mode": "subagent",
  // local: "model": "ollama/qwen3-coder:30b",
  "model": "anthropic/claude-sonnet-5-5",
  "prompt": "You are a code reviewer. Focus on security, performance, and maintainability.",
  "permission": {
    "edit": "deny"
  }
}
```

---

## Consejo práctico — Worktrees

<div class="cols">
<div>

**Problema:** dos sesiones de OpenCode en el mismo repo pueden pisarse los archivos.

> Sesión A refactoriza auth
> Sesión B añade feature
> → Ambas tocan los mismos archivos

**Solución:** `git worktree` crea directorios físicos separados vinculados al mismo `.git`.

```bash
# Crea directorio separado con nueva rama
git worktree add ../feature-auth -b feature/auth
# Sesión A en ./my-repo
# Sesión B en ../feature-auth
# Mismo .git, cero conflictos
```

</div>
<div>

- **2005** → Nace Git.
- **2015 (Git 2.5)** → Se introduce `git worktree` (con `add` y `prune`).
- **2016 (Git 2.10)** → Se añaden `lock` y `unlock`.
- **2018 (Git 2.17)** → Se incorporan `move` y `remove` para gestionar mejor los worktrees.
- **2024–2026** → Su adopción se dispara gracias a los agentes de IA (OpenCode, Claude Code, Codex, etc.): cada agente trabaja en su propio directorio sin interferir con los demás.

</div>
</div>

---

## Recursos y siguientes pasos

| Recurso | Enlaces |
|---|---|
| Documentación oficial | [opencode.ai](https://opencode.ai) |
| Curso interactivo | [opencode.school](https://opencode.school) |
| Código fuente | [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) |
| MCP | [mcp.directory](https://mcp.directory) · [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| Context7 | [context7.com](https://context7.com) |
| AgentSkills | [skills.sh](https://skills.sh) · [agentskills.io](https://agentskills.io) |
