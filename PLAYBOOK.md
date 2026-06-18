# Playbook: uso eficiente de Claude Code

> Basado en "Claude Code Token Savings Guide.md". Versión condensada y operativa para consulta rápida.

**Regla maestra:** Claude debe recibir el contexto justo para resolver la tarea, no todo el proyecto ni toda la historia del sprint.

---

## 1. Elegir modelo

| Modelo | Cuándo usarlo |
|---|---|
| **Sonnet** (default) | Coding, debugging, refactors, tests, docs técnicas, revisión de código, trabajo diario |
| **Haiku** | Resumir, clasificar, limpiar texto, reformatear, extracción simple, búsquedas simples |
| **Opus** (excepción) | Arquitectura, decisiones de alto impacto, incidentes complejos, post-mortems, seguridad |

Turbo/fast mode: **apagado por defecto**. Solo en demos, urgencias o sesiones aprobadas.

---

## 2. Elegir nivel de esfuerzo (`/effort`)

| Nivel | Uso |
|---|---|
| `low` | Cambios mecánicos: texto, formato, renombrar, imports, regex |
| `medium` (default) | Features pequeñas/medianas, bugs estándar, tests, refactors acotados |
| `high` | Arquitectura, incidentes, seguridad, performance, bugs intermitentes |

Agentes autónomos vía API: siempre fijar `max_turns`, `timeout_minutes`, `cost_limit_per_run`.

---

## 3. Gestión de sesión

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Nueva feature → nuevo contexto</p>
    <p>Cada feature o epic relevante empieza en una conversación nueva.</p>
  </div>
  <div class="card">
    <p class="card-title"><code>/rename</code></p>
    <p>Al cerrar una tarea relevante, p. ej. <code>/rename feat/auth-login</code>.</p>
  </div>
  <div class="card">
    <p class="card-title"><code>/clear</code></p>
    <p>Al cambiar de feature/epic, al pasar del 80% de contexto, o si Claude empieza a "olvidar".</p>
  </div>
  <div class="card">
    <p class="card-title"><code>/compact</code></p>
    <p>Solo con instrucciones explícitas de qué conservar (objetivo, archivos, decisiones, pendientes, riesgos) — nunca "a ciegas".</p>
  </div>
  <div class="card">
    <p class="card-title">Tip: contexto lleno → rewind</p>
    <p>Si el contexto está muy lleno, las respuestas ya pueden venir mal aunque no se note de inmediato. Si recibes 3 respuestas malas seguidas como máximo, no sigas insistiendo: usa <strong>rewind</strong> para volver a un punto anterior en vez de seguir reintentando en la misma sesión degradada.</p>
  </div>
</div>

---

## 4. Fórmula de prompt

Todo prompt debería incluir:

<ol class="timeline">
  <li><span class="step-num">1</span><span class="step-text">Qué se quiere lograr</span></li>
  <li><span class="step-num">2</span><span class="step-text">Qué archivos puede revisar (lista concreta)</span></li>
  <li><span class="step-num">3</span><span class="step-text">Qué no debe hacer</span></li>
  <li><span class="step-num">4</span><span class="step-text">Modelo / effort a usar</span></li>
  <li><span class="step-num">5</span><span class="step-text">Cómo validar el cambio</span></li>
  <li><span class="step-num">6</span><span class="step-text">Cuándo pedir permiso antes de ampliar alcance</span></li>
</ol>

```txt
Objetivo: [qué necesito conseguir]

Alcance: revisa solo [archivo 1] [archivo 2]

Restricciones: no refactorices fuera de alcance, no cambies dependencias.
Si necesitas más archivos, dime cuáles y por qué antes de abrirlos.

Modo: Sonnet, effort medium. Primero plan breve, después implementa.
Al final: resume archivos modificados y validaciones ejecutadas.
```

Evitar siempre: *"Revisa todo el repo / proyecto"*.

---

## 5. Terminal y logs

| Necesidad | Evitar | Usar |
|---|---|---|
| Estado repo | `git status` | `git status --short` |
| Archivos modificados | `git diff` | `git diff --name-only` / `--stat` |
| Historial | `git log` | `git log --oneline -n 10` |
| Leer archivo grande | `cat archivo` | `sed -n '1,160p' archivo` |
| Buscar texto | `grep` sin límite | `rg "texto" carpeta/ -n` |
| Logs | log completo | `tail -n 100` / `grep -i error \| tail -n 50` |

---

## 6. `CLAUDE.md` y documentación

`CLAUDE.md` breve: objetivo, stack, comandos frecuentes, convenciones, restricciones. **No** debe ser una wiki.

<div class="stat-line">
  <span class="stat-num">~100</span>
  <span class="stat-label">líneas objetivo · por encima ya se considera grande; 600+ es excesivo</span>
</div>

`CLAUDE.md` se carga por completo en el contexto **cada vez que se abre una conversación nueva**, aunque la tarea no lo necesite. Cuanto más largo, más tokens se gastan en cada sesión, incluso antes de escribir el primer prompt.

- Documentación extensa vive en `docs/` (architecture.md, testing.md, security.md, decisions.md...) y se referencia desde `CLAUDE.md`, no se duplica.
- Planes y TODOs van en el repo (`PLAN.md`, `TODO.md`), no solo en el chat.
- Todo repo debe tener `.claudeignore` (node_modules, dist, build, logs, *.csv/xlsx, .env, binarios...).

---

## 7. Herramientas, MCP, skills, agentes

<div class="card-grid cols-3">
  <div class="card">
    <p class="card-title">MCP</p>
    <p>Solo si está aprobado: debe resolver un problema claro, tener permisos auditables y coste justificado. Priorizar CLI (<code>gh</code>, <code>kubectl</code>, <code>docker</code>...) cuando sea suficiente.</p>
  </div>
  <div class="card">
    <p class="card-title">Skills</p>
    <p>Las corporativas pasan por PR, revisión por pares y pruebas en entorno no crítico antes de producción.</p>
  </div>
  <div class="card">
    <p class="card-title">Agentes</p>
    <p>Máximo 1–3 activos. Cada uno con objetivo, alcance, límite y formato de salida claros. Nunca "lanza varios agentes a revisar todo el proyecto".</p>
  </div>
</div>

---

## 8. Protocolos por tipo de tarea

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Tarea pequeña</p>
    <p class="card-meta">Haiku/Sonnet · effort low</p>
    <p>Archivo concreto, sin refactors.</p>
  </div>
  <div class="card">
    <p class="card-title">Feature mediana</p>
    <p class="card-meta">Sonnet · effort medium</p>
    <p>Plan de máx. 5 pasos, archivos delimitados, resumen final.</p>
  </div>
  <div class="card">
    <p class="card-title">Debugging</p>
    <p class="card-meta">Sonnet · effort medium/high</p>
    <p>Hipótesis antes de tocar código, logs filtrados.</p>
  </div>
  <div class="card">
    <p class="card-title">Arquitectura</p>
    <p class="card-meta">Opus si se justifica · effort high</p>
    <p>Sin código al inicio, alternativas + riesgos + recomendación.</p>
  </div>
  <div class="card">
    <p class="card-title">Revisión de PR</p>
    <p class="card-meta">Sonnet/Haiku</p>
    <p>Diff limitado, criterios claros (bugs, seguridad, tests, mantenibilidad).</p>
  </div>
</div>

---

## 9. Antipatrones a evitar

<div class="card-grid cols-2">
  <div class="card antipattern"><span class="badge-num">1</span><p>"Mira todo el repo" → delimitar archivos.</p></div>
  <div class="card antipattern"><span class="badge-num">2</span><p>Sesión infinita mezclando tareas → <code>/rename</code> + <code>/clear</code>.</p></div>
  <div class="card antipattern"><span class="badge-num">3</span><p>Pegar logs completos → filtrar con <code>grep</code>/<code>tail</code>.</p></div>
  <div class="card antipattern"><span class="badge-num">4</span><p>Opus para todo → Sonnet por defecto.</p></div>
  <div class="card antipattern"><span class="badge-num">5</span><p>MCP sin propósito claro.</p></div>
  <div class="card antipattern"><span class="badge-num">6</span><p>Agentes sin límite ni rol.</p></div>
  <div class="card antipattern"><span class="badge-num">7</span><p>Usar <code>/compact</code> como hábito → es un gasto de tokens (resume y reescribe todo el contexto). Mejor <code>/clear</code> y empezar de cero, o <code>/rename</code> si la tarea sigue activa.</p></div>
  <div class="card antipattern"><span class="badge-num">8</span><p>Tener todos los MCP siempre conectados → activa solo los que la tarea de hoy requiere; cada MCP conectado se carga (y consume tokens) en cada conversación nueva, lo necesites o no.</p></div>
</div>

---

## 10. Checklists rápidos

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Antes de empezar</p>
    <ul class="checklist">
      <li>¿Sonnet por defecto?</li>
      <li>¿Turbo apagado?</li>
      <li>¿Tarea delimitada?</li>
      <li>¿Archivos indicados?</li>
      <li>¿<code>.claudeignore</code> existe?</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Durante</p>
    <ul class="checklist">
      <li>Plan antes de cambios grandes</li>
      <li>Effort según complejidad</li>
      <li>No abrir todo el repo</li>
      <li>No pegar logs completos</li>
      <li>Decisiones en archivos del repo</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Al terminar</p>
    <ul class="checklist">
      <li>Resumen final</li>
      <li>Actualizar <code>PLAN.md</code>/<code>TODO.md</code></li>
      <li>Ejecutar validaciones</li>
      <li><code>/rename</code></li>
      <li><code>/compact</code> o <code>/clear</code> según corresponda</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Plataforma/Arquitectura</p>
    <ul class="checklist">
      <li>Modelo default por workspace</li>
      <li>Opus no-default</li>
      <li>Lista blanca de MCP</li>
      <li>Alertas de presupuesto (80/90/100%)</li>
      <li>Revisión mensual de consumo</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">IT/Seguridad</p>
    <ul class="checklist">
      <li>Revisar MCP antes de aprobar</li>
      <li><code>.env</code> ignorado</li>
      <li>Auditar automatizaciones con acceso a datos</li>
      <li>Revisar logs enviados a modelos</li>
    </ul>
  </div>
</div>

---

## 11. Criterio de sesión eficiente

Una sesión cumple el estándar si:

<ul class="checklist">
  <li>Tiene objetivo claro</li>
  <li>Usa el modelo correcto</li>
  <li>Contexto limitado a lo necesario</li>
  <li>Evita terminal output excesivo</li>
  <li>Guarda decisiones fuera del chat</li>
  <li>Termina con resumen, validación y limpieza</li>
</ul>

> El mejor ahorro no es usar menos Claude Code, sino hacer que Claude lea menos ruido y más contexto útil.
