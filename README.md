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
  .cols3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; font-size: 20px; }
  .cols3 > div { border: 2px solid var(--f5); border-radius: 8px; background: #FFF8F5; padding: 14px 18px; }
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
2. Instalación
3. Elegir modelo
4. Primeros pasos: modos de agente y comandos
5. Archivo de configuración
6. Arquitectura del agente
7. Contexto
8. Agent Skills

</div>
<div>

9. **Práctica: Contexto**
10. Tools y MCP
11. **Práctica: Tools**
12. Extensiones
13. **Práctica: Agente personalizado**
14. Recursos y próximos pasos

</div>
</div>

---

## ¿Qué es OpenCode?

> OpenCode no es "otro IDE". El agente razona, ejecuta herramientas, edita archivos e itera hasta resolver la tarea: tú describes el objetivo y revisas el resultado.


> **Tú describes** → Agente planifica → Agente edita → Agente ejecuta → Agente corrige → **Tú revisas**

<div class="cols3">
<div>

### Open source
Desarrollado principalmente en TypeScript; trabaja con proyectos en otros lenguajes.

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

## Instalación

### Instalar OpenCode

- **IDE AI-first (Desktop):** app nativa recomendada — [opencode.ai/download](https://opencode.ai/download)
- **VS Code Extension:** chat integrado en el editor — ID.
- **TUI (Terminal UI):** directo desde la terminal; más control, más potencia. Escribe opencode en el terminal. https://opencode.ai/product

---

## Elegir modelo

Lo más fácil es empezar con los modelos por defecto de **OpenCode Zen**, pero hay más opciones:

- **API remota de pago:** Anthropic, OpenAI, Gemini, etc. Ver en Connect provider pide clave de API
- **Gratuitas (por tiempo limitado):** [Hugging Face](https://huggingface.co/), [NVIDIA](https://build.nvidia.com/explore/discover), [Groq](https://groq.com/), [OpenRouter](https://openrouter.ai/), https://ollama.com/settings. Ver en Connect provider pide clave de API.
- **[Ollama](https://ollama.com/download) local:** herramienta para descargar y ejecutar modelos de lenguaje en tu propio equipo, sin depender de una API en la nube. Con 32 GB de RAM puedes probar modelos de 24–32B. Lista de modelos: https://ollama.com/library

```bash
ollama list
ollama pull gemma4
ollama launch opencode
```

---

## Primeros pasos

<div class="cols">
<div>

### Modos de agente

Tab para cambiar si están en la terminal o en la parte inferior en la app

| Modo | Qué hace |
|---|---|
| **Plan** | Piensa antes de actuar, sin editar archivos |
| **Build** | Edita archivos y ejecuta herramientas |

</div>
<div>

### Comandos básicos en el terminal

| Comando | Qué hace |
|---|---|
| `/init` | Genera AGENTS.md del proyecto |
| `Ctrl+P` | Muestra los comandos disponibles |
| `/session` | Vuelve a una sesión anterior |
| `/new` · `/exit` | Nueva sesión limpia o salir |

</div>
</div>


---

## Archivo de configuración

Global: `~/.config/opencode/opencode.jsonc` · 
Proyecto: `opencode.json`

```json
{ "$schema": "https://opencode.ai/config.json",
  "default_agent": "plan" }
```

Comandos personalizados `.md` que invocas manualmente con `/nombre`. Se guardan en `~/.config/opencode/commands/` o en el proyecto. https://opencode.ai/docs/commands

```markdown
# commands/summarize.md
---
description: Resume el proyecto
---
Give me a brief overview of this project.
What is it for and what are the main files?
```

</div>
</div>



---

## Arquitectura del agente

**Goal** (lo que pides) → **Context** (lo que sabe) → **Model** (LLM elegido) → **Tools** (lo que puede) → **Actions** (edita, ejecuta) → **Result** (tú revisas)

> **LLM:** interpreta y genera respuestas. **Agente:** combina un LLM con contexto y herramientas para planificar y ejecutar tareas; su calidad también depende de esos elementos.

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

</div>
</div>

---

## Agent Skills

Una **skill** reúne instrucciones y, opcionalmente, scripts o recursos para una tarea concreta. El agente la carga cuando la necesita.

- **[agentskills.io](https://agentskills.io/):** define el formato abierto Agent Skills y explica cómo crear una skill.

```text
my-skill/
├── SKILL.md   ← requerido
├── scripts/
└── assets/
```

- **[skills.sh](https://skills.sh/):** directorio para descubrir skills de la comunidad y consultar cómo instalarlas.

Ejemplo de instalación para OpenCode:

```bash
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -a opencode
```

> Revisa la fuente y el contenido antes de instalar una skill.

---

<!-- _class: lead -->

## Práctica 1 — Contexto

Explora una skill y aprende a compactar el contexto

---

## Práctica 1 — Contexto

**01 · Inicializa el proyecto.** AGENTS.md se incluye automáticamente en cada sesión.

```bash
/init
# OpenCode genera un AGENTS.md con el contexto del repo
```

**02 · Gestiona el contexto.** Cuando se llene, compáctalo. Usa `/session` para volver a sesiones anteriores.

```bash
/compact   # resume el contexto y continúa
/new       # nueva sesión si necesitas empezar limpio
```

---

## Práctica 1 — Contexto

**03 · Instala y explora una skill.**

Desde la terminal del proyecto:

```bash
npx skills add wshobson/agents --skill python-testing-patterns
```

`npx` puede pedir permiso para descargar el paquete `skills`. Selecciona OpenCode en el instalador, revisa la skill instalada y abre una sesión nueva con `/new`.

Pide al agente: «Carga `@python-testing-patterns` y resume sus instrucciones».

---

## Tools — lo que el agente puede hacer

### Built-in

| Tool | Capacidad |
|---|---|
| Filesystem | Leer, escribir, buscar |
| Terminal | Ejecutar comandos |
| Git | Historial, commits, ramas |
| Web | Fetch de páginas y APIs |

> **Pregunta clave:** ¿esto permite hacer algo? → **Tool**
> Capacidad atómica (ej.: buscar información actualizada).

---

## MCP — Model Context Protocol

Estándar abierto que conecta agentes con herramientas y fuentes de datos externas. Un **servidor MCP** ofrece esas capacidades al agente: por ejemplo, Playwright permite interactuar con páginas web.

- **[modelcontextprotocol.io](https://modelcontextprotocol.io/):** documentación y especificación del protocolo.
- **[mcp.directory](https://mcp.directory/):** directorio para descubrir servidores MCP.

```json
{
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": ["npx", "-y", "@playwright/mcp@latest"]
      }
    }
  }
}
```

---

<!-- _class: lead -->

## Práctica 2 — Tools y MCP

Conecta Playwright y úsalo para explorar una página web

---

## Práctica 2 — Tools y MCP

**01 · Configura Playwright MCP.** Requiere Node.js 20 o superior. En la terminal del proyecto:

```bash
opencode mcp add playwright -- npx -y @playwright/mcp@latest
opencode mcp list
```

Comprueba que `playwright` aparece conectado. Reinicia OpenCode si ya estaba abierto.

**02 · Pide al agente que explore una página** con Playwright:

```text
Abre https://example.com con Playwright y dime el título y los enlaces de la página.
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

## Práctica 3 — Crea un subagente personalizado

---

## Práctica 3 — Subagente personalizado

**01 · Crea un subagente personalizado para revisar código.** Los subagentes pueden tener un modelo y un prompt específicos para su tarea. Configúralo en `~/.config/opencode/opencode.json`.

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

## Recursos y siguientes pasos

| Recurso | Enlaces |
|---|---|
| Documentación oficial | [opencode.ai](https://opencode.ai) |
| Curso interactivo | [opencode.school](https://opencode.school) |
| Código fuente | [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) |
