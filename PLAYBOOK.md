# Playbook: uso eficiente de Claude Code

> Una guía para decidir, no solo para cumplir. Pensada para Dev, IT, IA, QA y Plataforma de PROEDUCA.

**Idea central:** Claude debe recibir el contexto justo para resolver bien la tarea, no todo el proyecto ni toda la historia del sprint.

---

## 1. Pensar el ahorro de tokens

Ahorrar tokens no significa usar menos Claude Code. Significa usarlo con más criterio.

Es fácil pensar que el coste de una sesión depende sobre todo de lo que escribes en el prompt. No es así: Claude Code consume por todo lo que tiene que cargar, leer, recordar, ejecutar y procesar para poder responderte.

<div class="card-grid cols-3">
  <div class="card"><p class="card-title">Conversación</p><p>Historial completo de la sesión, aunque ya no sea relevante para la tarea actual.</p></div>
  <div class="card"><p class="card-title">Archivos y CLAUDE.md</p><p>Todo lo que Claude abre, más el contenido de <code>CLAUDE.md</code> y memorias activas.</p></div>
  <div class="card"><p class="card-title">Herramientas</p><p>MCP conectados, agentes activos y outputs de terminal que entran al contexto.</p></div>
</div>

Por eso el problema casi nunca es "pedirle demasiado". El problema es pedirle algo razonable rodeado de demasiado contexto, demasiadas herramientas activas o demasiada conversación acumulada de sesiones anteriores que ya no aportan nada a la tarea de hoy.

Este playbook no es una lista de prohibiciones. Es un marco para decidir tres cosas en cada momento de trabajo: qué modelo usar, cuánto esfuerzo pedir, y qué contexto dejar entrar. El resto de secciones desarrolla cada una de esas decisiones.

> Claude debe recibir el contexto justo para resolver bien la tarea, no todo el proyecto ni toda la historia del sprint.

---

## 2. Tres decisiones previas

Antes de escribir el primer prompt de una sesión, hay tres decisiones que ya están determinando cuánto vas a gastar y qué tan buena va a ser la respuesta:

- **Qué modelo usar.** Haiku, Sonnet y Opus no son solo "más caro / más barato": tienen diferencias reales de profundidad de razonamiento. Usar el modelo equivocado no solo cuesta de más, también puede dar una respuesta peor calibrada para la tarea.
- **Qué nivel de esfuerzo pedir.** El `effort` cambia cuánto explora Claude antes de responder. No es un dial de "calidad", es un dial de "cuánto quiero que dude antes de decidir".
- **Qué contexto entra.** Qué archivos, qué historial de sesión, qué MCP y qué memorias están activos en el momento de preguntar. Esto es lo que más impacto tiene en el coste real, y es lo que más se descuida.

Estas tres decisiones se toman juntas, no en aislado: una tarea mecánica con poco contexto puede resolverse con Haiku y effort low; una decisión de arquitectura necesita Opus, effort high y, aun así, un contexto deliberadamente acotado. Las siguientes secciones desarrollan cada una.

---

## 3. Elegir modelo

Elegir modelo es una decisión de coste, calidad y profundidad — no una preferencia. La pregunta correcta no es "¿cuál es el mejor modelo?", sino "¿cuál es suficiente para esta tarea?". Pedirle a un modelo más caro que resuelva algo mecánico no mejora el resultado; solo lo encarece y, a veces, lo hace más lento.

### Los tres modelos, lado a lado

<div class="compare-grid">
  <div class="compare-col">
    <p class="compare-name">Haiku</p>
    <p class="compare-tagline">Tarea simple, mecánica o de bajo riesgo. No hace falta que Claude "piense".</p>
    <p class="compare-label">Ejemplos</p>
    <ul class="compare-list">
      <li>Cambiar el color de un botón</li>
      <li>Modificar un texto de interfaz</li>
      <li>Ordenar imports</li>
      <li>Resumir un output corto</li>
      <li>Clasificar logs simples</li>
    </ul>
    <p class="compare-label">Evita</p>
    <p class="compare-note is-avoid">Reformatear un archivo o resumir un log de 20 líneas con Opus o Sonnet high. No hay razonamiento que ganar ahí.</p>
    <p class="compare-label">Mejor</p>
    <p class="compare-note is-good">"Usa Haiku. Necesito un resumen corto de estos logs y una lista de posibles causas, nada más."</p>
  </div>
  <div class="compare-col">
    <p class="compare-name">Sonnet</p>
    <p class="compare-tagline">El modelo de trabajo diario. Por defecto, salvo razón concreta para cambiar.</p>
    <p class="compare-label">Ejemplos</p>
    <ul class="compare-list">
      <li>Implementar una feature</li>
      <li>Corregir un bug estándar</li>
      <li>Refactor acotado a un módulo</li>
      <li>Escribir tests</li>
      <li>Revisar un PR</li>
    </ul>
    <p class="compare-label">Evita</p>
    <p class="compare-note is-avoid">Cambiar de modelo cada dos prompts "para probar". Sonnet aguanta la mayoría del trabajo de un sprint sin ayuda de Opus.</p>
    <p class="compare-label">Mejor</p>
    <p class="compare-note is-good">Empezar siempre en Sonnet y subir a Opus solo cuando la tarea lo justifique explícitamente.</p>
  </div>
  <div class="compare-col">
    <p class="compare-name">Opus</p>
    <p class="compare-tagline">Tareas donde equivocarse sea caro. Piensa mejor, no "hace todo mejor".</p>
    <p class="compare-label">Ejemplos</p>
    <ul class="compare-list">
      <li>Decidir una arquitectura</li>
      <li>Analizar un incidente en producción</li>
      <li>Planificar una migración</li>
      <li>Revisar una especificación crítica</li>
      <li>Evaluar riesgos de seguridad o datos</li>
    </ul>
    <p class="compare-label">Evita</p>
    <p class="compare-note is-avoid">"Usa Opus para todo porque responde mejor." Es la forma más rápida de disparar el consumo de un workspace.</p>
    <p class="compare-label">Mejor</p>
    <p class="compare-note is-good">"Usa Opus solo para analizar alternativas, riesgos e impacto. No escribas código todavía."</p>
  </div>
</div>

> Si la tarea no necesita razonamiento profundo, usar un modelo más caro no aporta valor — solo aporta coste. Y si la decisión es cara de equivocar, Opus piensa mejor; el resto del tiempo, Sonnet es el punto de equilibrio.

### Tabla de decisión

| Situación | Modelo recomendado | Por qué |
|---|---|---|
| Cambiar color de un botón | Haiku o Sonnet | Tarea mecánica |
| Ajustar copy | Haiku | Bajo riesgo |
| Implementar una feature | Sonnet | Trabajo normal |
| Debugging estándar | Sonnet | Necesita contexto moderado |
| Bug complejo o intermitente | Sonnet high u Opus | Requiere hipótesis |
| Plan de arquitectura | Opus | Alto impacto |
| Post-mortem de incidente | Opus | Necesita análisis profundo |

---

## 4. Ajustar el esfuerzo

El nivel de esfuerzo (`/effort`) no es un indicador de "calidad de la respuesta". Es un indicador de cuánto tiempo dedica Claude a explorar alternativas antes de decidirse por una. Más effort no siempre significa mejor resultado: también significa más coste, más tiempo de espera y, en tareas simples, más vueltas innecesarias antes de llegar a algo que ya sabías que era la respuesta correcta.

### Low

Claude tiende a quedarse cerca de la primera solución razonable. Úsalo cuando ya sabes lo que quieres y no necesitas que explore.

```txt
Cambia este botón de primary a secondary. No revises arquitectura.
```

Riesgo: si la tarea sí requería análisis (por ejemplo, ese botón dispara una lógica de negocio que no es obvia a simple vista), effort low puede dejar pasar algo importante.

### Medium

Claude analiza más alternativas antes de responder, sin sobredimensionar el análisis. Es el valor por defecto razonable para el trabajo diario.

```txt
Hay un bug en la selección de asignaturas. Revisa estos archivos
y propón un plan corto antes de tocar código.
```

### High

Claude dedica más razonamiento a hipótesis, riesgos y caminos posibles. Úsalo cuando el coste de una decisión mal pensada es mayor que el coste de pensarla más.

```txt
Tenemos un fallo intermitente en producción. Analiza hipótesis
antes de proponer cambios.
```

| Effort | Cómo se comporta | Cuándo usarlo | Riesgo |
|---|---|---|---|
| `low` | Respuesta más directa, cerca de la primera solución razonable | Cambios mecánicos | Puede infra-analizar |
| `medium` | Analiza opciones razonables sin sobredimensionar | Trabajo diario | Coste moderado |
| `high` | Explora hipótesis, riesgos y alternativas | Arquitectura, incidentes, bugs intermitentes | Más coste y tiempo |

---

## 5. Gestionar sesiones

La gestión de sesión es, en la práctica diaria, donde más se nota la diferencia entre una cuenta de Claude Code cara y una razonable. El error típico no es un prompt mal escrito: es una conversación de tres días que mezcla cuatro tareas distintas y arrastra decisiones que ya no aplican.

Hay cinco herramientas para esto, y cada una resuelve un problema distinto — no son intercambiables. <code>/rename</code>, <code>/clear</code>, <code>/rewind</code> y <code>/btw</code> son las recomendadas para el día a día; <code>/compact</code> es la que requiere más criterio antes de usarla.

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title"><span class="tag tag-recommended">Recomendado</span> <code>/rename</code></p>
    <p>Trazabilidad antes de cerrar o limpiar una sesión. <code>/rename fix-selection-alerts</code> te permite recuperarla después sin adivinar cuál era cuál en una lista de conversaciones sin nombre.</p>
  </div>
  <div class="card">
    <p class="card-title"><span class="tag tag-recommended">Recomendado</span> <code>/clear</code></p>
    <p>La opción preferida al cambiar de feature o cuando la sesión ya no necesita conservar el historial. Si ya no necesitas el contexto anterior, no lo compactes: límpialo.</p>
  </div>
  <div class="card">
    <p class="card-title"><span class="tag tag-recommended">Recomendado</span> <code>/rewind</code></p>
    <p>Para cuando Claude se fue por un camino equivocado y seguir corrigiendo encima del error solo añade ruido. Si tras 2-3 respuestas sigue mal, vuelve al punto anterior y replantea.</p>
  </div>
  <div class="card">
    <p class="card-title"><span class="tag tag-recommended">Recomendado</span> <code>/btw</code></p>
    <p>Pregunta puntual sobre lo que Claude ya sabe de la sesión actual, sin tocar herramientas ni archivos y sin que la pregunta ni la respuesta queden en el historial principal. Útil para una duda rápida que no debería inflar el contexto ni justificar un subagente.</p>
  </div>
</div>

<div class="card">
  <p class="card-title"><code>/compact</code></p>
  <p>Resume la sesión para seguir trabajando: reescribe y comprime todo el contexto, así que puede perder matices. Úsalo solo cuando sigues en la misma tarea y hay decisiones útiles que merece la pena conservar — si ya cambiaste de feature, Claude lleva varias respuestas mal encaminadas, o lo único que necesitas es empezar limpio, usa <code>/clear</code> o <code>/rewind</code> en su lugar. No es la opción "segura" por defecto.</p>
</div>

> Clear cuando cambias de tarea. Rewind cuando Claude tomó un mal camino. Rename para dejar trazabilidad. Btw para una pregunta rápida que no debe quedar en el historial.

---

## 6. Gestionar el contexto

Una parte enorme del consumo no ocurre en el prompt que escribes, sino en lo que Claude tiene que leer para poder responderlo: archivos completos cuando solo hacía falta una función, salidas de terminal larguísimas, logs sin filtrar, diffs enteros cuando un resumen bastaba.

La idea de fondo es simple: Claude no necesita ver todo lo que devuelve la terminal. Necesita ver la parte útil para decidir.

| Necesidad | Evitar | Usar |
|---|---|---|
| Estado del repo | `git status` | `git status --short` |
| Archivos modificados | `git diff` completo | `git diff --name-only` / `--stat` |
| Historial | `git log` largo | `git log --oneline -n 10` |
| Leer archivo grande | `cat archivo` | `sed -n '1,160p' archivo` |
| Buscar texto | `grep` sin límite | `rg "texto" carpeta/ -n` |
| Logs | log completo | `tail -n 100` / `grep -i error \| tail -n 50` |

La misma lógica aplica a los archivos que le dices a Claude que revise: indicar archivos concretos en vez de "revisa todo el repo" no es una formalidad, es lo que evita que explore módulos irrelevantes y termine razonando sobre código que no tiene nada que ver con tu tarea.

Existen herramientas tipo RTK que actúan como proxy de CLI y compactan automáticamente las salidas de comandos antes de que lleguen al modelo. Pueden ser útiles, pero no son un estándar a instalar sin revisión: primero pruébalas en un repositorio no crítico, compara la salida normal contra la compactada, y confirma que no está ocultando errores importantes antes de aprobarlas como herramienta corporativa.

> La compactación automática de outputs puede ahorrar tokens, pero también puede ocultar señales importantes. Se prueba primero, no se asume.

---

## 7. CLAUDE.md y memorias

Claude Code puede tener varias capas de instrucciones activas a la vez, y todas suman al contexto de cada sesión, lo necesites o no. No todo debe vivir en `CLAUDE.md`: cada cosa pertenece a un nivel distinto, y mezclar niveles es una de las formas más comunes de inflar el contexto sin notarlo.

Las capas, de más general a más específica:

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Global / Enterprise</p>
    <p>Seguridad, permisos, modelos permitidos, MCP aprobados, límites de coste, reglas corporativas. No detalles de un proyecto específico.</p>
  </div>
  <div class="card">
    <p class="card-title">Personal (<code>~/.claude/CLAUDE.md</code>)</p>
    <p>Preferencias propias que se cargan en <strong>todos</strong> tus proyectos: estilo de resumen, formato de respuesta, comandos que prefieres. No decisiones técnicas de un repo concreto.</p>
  </div>
  <div class="card">
    <p class="card-title">Proyecto (<code>CLAUDE.md</code>)</p>
    <p>Lo que Claude necesita saber casi siempre en ese repo: stack, comandos frecuentes, estructura, convenciones, restricciones. Si no se usa casi siempre, no va aquí.</p>
  </div>
  <div class="card">
    <p class="card-title">Local (<code>CLAUDE.local.md</code>)</p>
    <p>Igual de personal que el nivel anterior, pero acotado a <strong>este repo únicamente</strong> (va en <code>.gitignore</code>, no se sube). Notas o contexto temporal que fácilmente acumula cosas que solo tenían sentido para ti, una semana concreta.</p>
  </div>
  <div class="card">
    <p class="card-title">Auto memory</p>
    <p>Si está activada, suma información persistida entre sesiones — útil, pero contexto que se carga sin pedirlo cada vez.</p>
  </div>
</div>

<div class="stat-line">
  <span class="stat-num">~100</span>
  <span class="stat-label">líneas objetivo en CLAUDE.md de proyecto · por encima ya se considera grande; 600+ es excesivo</span>
</div>

> `CLAUDE.md` se carga por completo en el contexto cada vez que se abre una conversación nueva, aunque la tarea no lo necesite. Cuanto más largo, más tokens se gastan en cada sesión, incluso antes de escribir el primer prompt.

---

## 8. MCPs: solo lo necesario

Un MCP amplía lo que Claude puede ver o hacer. Eso es justo lo que lo hace valioso y, al mismo tiempo, lo que añade contexto, herramientas y superficie de riesgo a cada sesión donde está activo — lo uses o no en esa tarea concreta.

No hay que tener todos los MCP conectados al mismo tiempo. Hay que conectar el que necesitas para la tarea de hoy:

- si vas a trabajar con repositorios, un MCP de GitHub/GitLab puede tener sentido;
- si vas a revisar incidentes, uno de observabilidad o Sentry puede tener sentido;
- si no estás tocando bases de datos en esta tarea, no conectes el MCP de base de datos "por si acaso";
- si puedes resolverlo con CLI (`gh`, `kubectl`, `docker`...), normalmente es más eficiente y más auditable que añadir un MCP.

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title"><span class="tag tag-avoid">Evita</span></p>
    <p>Dejar conectados todos los MCP aprobados "porque ya están instalados". Cada uno se carga en cada conversación nueva, lo necesites o no.</p>
  </div>
  <div class="card">
    <p class="card-title"><span class="tag tag-good">Mejor</span></p>
    <p>Activar el MCP justo antes de la tarea que lo necesita y desactivarlo cuando ya no aporta. Antes de aprobar uno nuevo, valida qué problema resuelve, qué datos expone, qué permisos pide y si existe alternativa por CLI.</p>
  </div>
</div>

> MCP conectado debe tener propósito activo. Si no se usa, se desactiva.

---

## 9. Skills y agentes

MCP, skill y agente resuelven problemas distintos, aunque a veces se mezclan en la conversación:

- **MCP** conecta a Claude con herramientas o fuentes externas (un repo, una base de datos, un sistema de observabilidad).
- **Skill** es un procedimiento reutilizable: una secuencia de pasos que ya sabes que funciona y quieres poder invocar por nombre.
- **Agent/subagent** delega una tarea completa con un rol propio, su propio contexto y un criterio de finalización.

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Buenos casos de skill</p>
    <p>Checklist de release · revisión de PR · smoke test · generación de changelog · validación de accesibilidad · deploy interno. Procesos repetitivos y bien definidos.</p>
  </div>
  <div class="card">
    <p class="card-title">Buenos casos de agente</p>
    <p>Revisar logs con un objetivo concreto · resumir documentación extensa · analizar tests fallidos · revisar seguridad de un cambio puntual. Cada uno con rol, alcance y salida esperada.</p>
  </div>
</div>

> Cada agente debe tener rol, alcance, límite y salida esperada. Sin eso, no es un agente: es exploración sin control.

---

## 10. Caché en entorno Enterprise

El caché ayuda cuando Claude puede reutilizar partes estables del contexto en lugar de procesarlas de nuevo en cada turno. En una empresa esto importa especialmente porque hay instrucciones, herramientas, `CLAUDE.md` y patrones que se repiten entre sesiones y entre personas distintas del mismo equipo.

Pero el caché funciona mejor cuando el contexto estable se mantiene estable. Si cambias el `CLAUDE.md` cada día, activas y desactivas MCP sin necesidad, o reescribes las instrucciones base en cada sesión, estás invalidando el caché constantemente sin notarlo — y pagando el coste completo cada vez.

Buenas prácticas:

- mantener las instrucciones globales y de proyecto estables en el tiempo;
- no reescribir `CLAUDE.md` todo el tiempo por ajustes menores;
- separar instrucciones permanentes de datos variables (lo que cambia cada vez no debería vivir mezclado con lo que nunca cambia);
- evitar activar/desactivar herramientas o MCP sin necesidad real;
- usar skills para procedimientos largos que no siempre se necesitan, en vez de repetirlos en el contexto base de cada sesión;
- mantener la documentación modular, para que lo estable y lo variable no terminen en el mismo archivo.

> El caché ayuda, pero no sustituye una buena gestión de contexto. Si la conversación crece demasiado, aunque haya caché, la sesión se vuelve más pesada y menos clara.

### Buena práctica al pausar una tarea

Si vas a retomar una tarea después de una pausa larga —especialmente al día siguiente—, no sigas escribiendo en una conversación pesada: el caché ayuda mientras el contexto sigue "caliente", pero cuando caduca, una conversación larga puede volver a cobrarse como si fuera nueva. Antes de cerrar la sesión, pídele a Claude que prepare el traspaso:

```txt
No he terminado esta tarea y voy a retomarla más tarde.

Resume el estado actual en formato:
- objetivo de la tarea;
- archivos modificados o revisados;
- decisiones tomadas;
- pendientes;
- riesgos;
- próximo paso recomendado.

Después, déjame un prompt breve para iniciar un chat nuevo
y continuar desde aquí sin arrastrar todo el contexto.
```

> Genera primero un resumen de estado y continúa en una sesión nueva — no sigas acumulando contexto en una conversación ya pesada.

---

## 11. Checklist final para Dev, IT, IA y Plataforma

<div class="card-grid cols-2">
  <div class="card">
    <p class="card-title">Antes de empezar</p>
    <ul class="checklist">
      <li>¿Sonnet por defecto, salvo razón concreta?</li>
      <li>¿Turbo apagado?</li>
      <li>¿La tarea está delimitada a archivos concretos?</li>
      <li>¿Existe <code>.claudeignore</code> en el repo?</li>
      <li>¿La sesión corresponde a esta feature, o necesito una nueva?</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Durante</p>
    <ul class="checklist">
      <li>Pedir plan antes de cambios grandes</li>
      <li>Effort acorde a la complejidad real</li>
      <li>No abrir todo el repo sin necesidad</li>
      <li>No pegar logs completos</li>
      <li>Decisiones importantes en archivos del repo, no solo en el chat</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Al terminar</p>
    <ul class="checklist">
      <li>Pedir resumen final</li>
      <li>Actualizar <code>PLAN.md</code> / <code>TODO.md</code></li>
      <li>Ejecutar validaciones o tests</li>
      <li><code>/rename</code> antes de cerrar</li>
      <li><code>/compact</code> si sigue la misma tarea, <code>/clear</code> si no</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">Plataforma / Arquitectura</p>
    <ul class="checklist">
      <li>Modelo por defecto definido por workspace</li>
      <li>Opus como elección explícita, no default</li>
      <li>Lista blanca de MCP aprobados</li>
      <li>Alertas de presupuesto (80/90/100%)</li>
      <li>Revisión periódica de consumo, cache hits y uso por modelo</li>
    </ul>
  </div>
  <div class="card">
    <p class="card-title">IT / Seguridad</p>
    <ul class="checklist">
      <li>Revisar cada MCP antes de aprobarlo</li>
      <li>Confirmar que <code>.env</code> y credenciales están ignorados</li>
      <li>Auditar automatizaciones con acceso a datos</li>
      <li>Revisar qué logs llegan realmente al modelo</li>
    </ul>
  </div>
</div>

Una sesión cumple el estándar si tiene un objetivo claro, usa el modelo correcto, limita el contexto a lo necesario, evita terminal output excesivo, guarda las decisiones fuera del chat, y termina con resumen, validación y limpieza.

> El mejor ahorro no es usar menos Claude Code, sino hacer que Claude lea menos ruido y más contexto útil.
