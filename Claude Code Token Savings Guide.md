# Guía de ahorro de tokens y uso eficiente de Claude Code

**Dirigida a:** equipos Dev, IT, IA, QA, Arquitectura y Plataforma de PROEDUCA  
**Objetivo:** usar Claude Code de forma más eficiente, reduciendo consumo de tokens y costes sin perder productividad.  
**Uso recomendado:** wiki interna, onboarding técnico, buenas prácticas de equipo y checklist operativo.

---

## 1. Resumen ejecutivo

Claude Code puede acelerar mucho el trabajo técnico, pero su coste puede crecer rápido si se usa sin control.

El principal problema no suele ser “pedirle demasiadas cosas”, sino hacer que Claude procese demasiado contexto innecesario:

- conversaciones eternas;
- archivos que no necesita;
- salidas de terminal larguísimas;
- logs completos;
- diffs enormes;
- MCP conectados sin uso claro;
- agentes activos sin límite;
- `CLAUDE.md` demasiado largo;
- planes y decisiones guardados solo en el chat.

La regla general es:

> Claude Code debe recibir el contexto justo para resolver bien la tarea, no todo el proyecto ni toda la historia del sprint.

---

## 2. Las 10 reglas rápidas

Estas son las reglas mínimas que todo equipo debería seguir.

### 1. Usar Sonnet por defecto

Sonnet debe ser el modelo habitual para:

- coding;
- debugging;
- refactors;
- tests;
- documentación técnica;
- revisión de código;
- trabajo diario en IDE.

---

### 2. Reservar Opus para tareas críticas

Opus no debe usarse como modelo por defecto.

Solo debería usarse para:

- arquitectura;
- decisiones técnicas de alto impacto;
- incidentes complejos;
- post-mortems;
- especificaciones críticas;
- debugging muy difícil;
- riesgos de seguridad, datos o infraestructura.

---

### 3. Usar Haiku para tareas simples

Cuando la tarea sea mecánica o de bajo riesgo, usar Haiku si está disponible.

Ejemplos:

- resumir;
- clasificar;
- limpiar texto;
- transformar formato;
- búsquedas simples;
- extracción de información;
- análisis preliminar.

---

### 4. No activar Turbo por defecto

Turbo, fast mode o cualquier modo de mayor velocidad debe estar apagado por defecto.

Solo usarlo en:

- demos;
- urgencias;
- situaciones aprobadas;
- sesiones donde la velocidad sea más importante que el coste.

---

### 5. No trabajar todo el sprint en una sola sesión

Cada sesión debe tener un objetivo claro.

Cuando cambie la feature, debe cambiar también el contexto.

Usar:

```txt
/rename
/clear
```

---

### 6. Compactar con intención

Usar `/compact` cuando se quiera seguir en la misma sesión, pero limpiando ruido.

No usar compactación “a ciegas”.

Ejemplo:

```txt
/compact Conserva solo el objetivo actual, archivos modificados, decisiones tomadas, pendientes y riesgos abiertos. Descarta exploraciones antiguas.
```

---

### 7. Pedirle a Claude que lea solo lo necesario

Evitar:

```txt
Revisa todo el proyecto.
```

Mejor:

```txt
Revisa solo estos archivos. Si necesitas abrir más, dime primero cuáles y por qué.
```

---

### 8. Mantener planes y TODOs fuera del chat

Las decisiones importantes deben vivir en el repositorio, no solo en la conversación.

Usar archivos como:

```txt
PLAN.md
TODO.md
docs/architecture.md
docs/testing.md
docs/decisions.md
```

---

### 9. Optimizar salidas de terminal

No enviar a Claude salidas gigantes si no hacen falta.

Preferir comandos compactos:

```bash
git status --short
git diff --stat
git diff --name-only
git log --oneline -n 10
pytest -q
```

---

### 10. No instalar MCP, skills o agents “por probar” en producción

Toda herramienta adicional debe tener:

- propósito claro;
- revisión técnica;
- control de coste;
- aprobación si afecta a producción;
- límites de uso.

---

## 3. Modelo mental: por qué se gastan tantos tokens

Claude Code no funciona como una persona que “recuerda” todo sin coste.

En cada interacción necesita trabajar con contexto:

- instrucciones del sistema;
- configuración del proyecto;
- `CLAUDE.md`;
- conversación previa;
- archivos leídos;
- resultados de comandos;
- herramientas disponibles;
- MCP;
- subagents;
- respuesta nueva.

Aunque exista caché, cada turno puede seguir acumulando coste si el contexto crece o cambia demasiado.

Por eso, el ahorro viene de tres decisiones:

1. menos contexto innecesario;
2. modelo adecuado para cada tarea;
3. herramientas y agentes con límites.

---

## 4. Estrategia de modelos

### 4.1. Sonnet: modelo base para el día a día

Sonnet debe ser el modelo principal para el trabajo normal.

Usarlo para:

- implementar funcionalidades;
- corregir bugs;
- generar tests;
- revisar código;
- hacer refactors localizados;
- explicar componentes;
- documentar flujos técnicos;
- trabajar en branches activas;
- analizar errores estándar.

**Regla práctica:**

> Si es trabajo habitual de desarrollo, empieza con Sonnet.

---

### 4.2. Haiku: modelo para tareas simples

Haiku debe usarse cuando la tarea no requiere razonamiento profundo.

Usarlo para:

- resúmenes rápidos;
- búsqueda simple en documentación;
- extracción de datos;
- clasificación;
- reformateo;
- limpieza de texto;
- validaciones simples;
- revisión ligera de logs;
- tareas repetitivas.

**Ejemplo:**

```txt
Usa Haiku si está disponible. Solo necesito un resumen corto de estos logs y una lista de posibles causas.
```

---

### 4.3. Opus: modelo para alto impacto

Opus debe usarse solo cuando la calidad del razonamiento sea más importante que el coste.

Usarlo para:

- decisiones de arquitectura;
- diseño de sistemas;
- decisiones con impacto en seguridad;
- análisis de incidentes;
- bugs difíciles;
- migraciones complejas;
- revisiones críticas;
- post-mortems;
- especificaciones técnicas complejas.

**Evitar:**

```txt
Usa Opus para todo porque responde mejor.
```

**Mejor:**

```txt
Usa Opus solo para analizar alternativas, riesgos e impacto. No escribas código todavía.
```

---

## 5. Uso de Turbo o fast mode

Turbo debe estar apagado por defecto.

Solo se recomienda para:

- demos;
- workshops;
- sesiones críticas;
- entregas urgentes;
- situaciones aprobadas por el responsable técnico.

No debería usarse como configuración permanente del workspace.

**Regla práctica:**

> Si no hay prisa real, no actives Turbo.

---

## 6. Nivel de esfuerzo y thinking tokens

Claude no siempre necesita razonar con la misma profundidad.

Si el entorno permite configurar `/effort`, usar esta lógica:

---

### 6.1. `low`: tareas mecánicas

Usar para:

- cambiar textos;
- formatear;
- renombrar variables;
- ajustar estilos;
- modificar imports;
- aplicar una regex;
- hacer cambios pequeños y localizados.

Prompt recomendado:

```txt
Usa effort low. Es una tarea mecánica y localizada. No hagas análisis amplio del proyecto.
```

---

### 6.2. `medium`: trabajo normal

Usar como valor por defecto.

Sirve para:

- implementar features pequeñas o medianas;
- corregir bugs estándar;
- revisar componentes;
- escribir tests;
- hacer refactors acotados;
- documentar funcionalidades.

Prompt recomendado:

```txt
Usa effort medium. Analiza solo los archivos necesarios y evita explorar el repositorio completo.
```

---

### 6.3. `high`: problemas complejos

Usar solo para:

- arquitectura;
- incidentes;
- seguridad;
- performance;
- bugs intermitentes;
- migraciones complejas;
- decisiones transversales.

Prompt recomendado:

```txt
Usa effort high solo para analizar alternativas y riesgos. Antes de modificar código, propón un plan breve.
```

---

### 6.4. Límites en agentes autónomos

En automatizaciones o agentes que usen API, configurar límites como:

```txt
MAX_THINKING_TOKENS
max_turns
timeout_minutes
cost_limit_per_run
```

No se deben desplegar agentes sin límite de interacción.

---

## 7. Gestión de sesiones

La gestión de sesiones es una de las formas más importantes de ahorrar tokens.

Una mala práctica es mantener una conversación enorme durante días o semanas.

Una buena práctica es trabajar con sesiones pequeñas, claras y bien nombradas.

---

### 7.1. Cuándo usar `/rename`

Usar `/rename` al cerrar una tarea relevante.

Ejemplos:

```txt
/rename feat/auth-login
/rename fix/table-selection
/rename refactor/user-permissions
/rename docs/testing-guide
/rename incident/payment-timeout
```

Esto ayuda a mantener trazabilidad y evita mezclar tareas distintas.

---

### 7.2. Cuándo usar `/clear`

Usar `/clear` cuando:

- cambia la feature;
- cambia la epic;
- empieza una tarea no relacionada;
- la sesión tiene demasiado historial;
- el contexto está cerca del 80%;
- ha pasado más de un día desde el último uso intensivo;
- Claude empieza a responder con información antigua;
- hay demasiadas exploraciones previas en la conversación.

**Regla práctica:**

> Nueva feature = nuevo contexto.

---

### 7.3. Cuándo usar `/compact`

Usar `/compact` cuando se quiere continuar en la misma sesión pero reduciendo ruido.

Ejemplo:

```txt
/compact Conserva solo:
- objetivo actual;
- decisiones tomadas;
- archivos modificados;
- pendientes;
- riesgos abiertos;
- comandos de validación ejecutados.

Descarta exploraciones antiguas, hipótesis descartadas y detalles que ya no sean relevantes.
```

No conviene depender solo de la auto-compactación. Es mejor decirle explícitamente qué conservar.

---

## 8. Cómo pedir contexto sin gastar de más

El prompt debe delimitar la tarea.

Un prompt demasiado abierto genera exploraciones innecesarias.

---

### 8.1. Evitar prompts abiertos

Evitar:

```txt
Revisa todo el repo y dime qué cambiar.
```

Evitar:

```txt
Analiza todo el proyecto y mejora lo que veas.
```

Evitar:

```txt
Mira todos los archivos relacionados.
```

---

### 8.2. Usar prompts delimitados

Mejor:

```txt
Necesito corregir este bug: [descripción].

Usa Sonnet y effort medium.

Revisa solo estos archivos:
- src/components/SubjectTable.tsx
- src/hooks/useSubjects.ts
- src/pages/ForecastDetail.tsx

No hagas refactors generales.
No cambies estilos no relacionados.
Si necesitas abrir más archivos, dime cuáles y por qué antes de hacerlo.

Primero dame un plan breve y luego aplica los cambios.
```

---

### 8.3. Fórmula recomendada

Un buen prompt para Claude Code debería incluir:

1. qué se quiere lograr;
2. qué archivos puede revisar;
3. qué no debe hacer;
4. qué modelo o effort usar;
5. cómo validar el cambio;
6. cuándo debe pedir permiso antes de ampliar alcance.

Plantilla:

```txt
Objetivo:
[qué necesito conseguir]

Alcance:
Revisa solo:
- [archivo 1]
- [archivo 2]
- [archivo 3]

Restricciones:
- No refactorices código no relacionado.
- No cambies estilos fuera del alcance.
- No modifiques dependencias.
- Si necesitas abrir más archivos, dime cuáles y por qué.

Modo de trabajo:
- Usa Sonnet.
- Usa effort medium.
- Primero propón un plan breve.
- Después implementa.
- Al final resume archivos modificados y tests ejecutados.
```

---

## 9. Optimización de salidas de terminal

Una parte importante del consumo ocurre cuando Claude recibe salidas largas de comandos.

Ejemplos problemáticos:

```bash
tree
cat archivo-largo.ts
git diff
git log
npm test
pytest
docker logs
kubectl logs
```

Muchas veces Claude no necesita toda la salida. Necesita una versión compacta.

---

### 9.1. Comandos recomendados

| Necesidad | Evitar | Mejor |
|---|---|---|
| Ver estado del repo | `git status` completo | `git status --short` |
| Ver archivos modificados | `git diff` completo | `git diff --name-only` |
| Ver resumen de cambios | `git diff` completo | `git diff --stat` |
| Ver historial | `git log` largo | `git log --oneline -n 10` |
| Leer archivo grande | `cat archivo` | `sed -n '1,160p' archivo` |
| Buscar texto | `grep` sin límite | `rg "texto" carpeta/ -n` |
| Ver tests | salida completa | modo quiet si existe |
| Ver logs | logs completos | últimas líneas o filtro por error |

---

### 9.2. Ejemplos útiles

```bash
git status --short
```

```bash
git diff --stat
```

```bash
git diff --name-only
```

```bash
git log --oneline -n 10
```

```bash
rg "selectedSubjects" src/ -n
```

```bash
sed -n '1,160p' src/components/SubjectTable.tsx
```

```bash
pytest -q
```

```bash
npm test -- --runInBand
```

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

### 9.3. Regla para logs

No pegar logs completos salvo que sea imprescindible.

Primero intentar:

```bash
tail -n 100 app.log
```

```bash
grep -i "error" app.log | tail -n 50
```

```bash
kubectl logs [pod] --tail=100
```

```bash
docker logs [container] --tail=100
```

---

### 9.4. Herramientas tipo RTK

Existen herramientas como RTK que actúan como proxy de CLI y compactan salidas de comandos antes de que lleguen al modelo.

Pueden ser útiles para:

- `ls`;
- `tree`;
- `cat`;
- `grep`;
- `rg`;
- `git status`;
- `git diff`;
- `git log`;
- `npm test`;
- `pytest`;
- `docker ps`.

Sin embargo, no deberían instalarse directamente en producción sin revisión.

Recomendación para PROEDUCA:

1. probar en un repo no crítico;
2. comparar salida normal vs salida compactada;
3. validar que no oculta errores importantes;
4. revisar seguridad;
5. confirmar compatibilidad con Claude Code y flujos internos;
6. medir ahorro real;
7. decidir si se aprueba como herramienta corporativa.

**Regla práctica:**

> Claude no necesita leer toda la terminal. Necesita leer la parte útil para decidir bien.

---

## 10. `CLAUDE.md`

`CLAUDE.md` debe ser una guía breve para que Claude entienda el proyecto.

No debe convertirse en una wiki completa.

---

### 10.1. Qué debe incluir

Incluir:

- objetivo del proyecto;
- stack principal;
- estructura básica del repo;
- comandos frecuentes;
- convenciones de código;
- reglas de testing;
- reglas de seguridad;
- criterios de done;
- restricciones importantes;
- qué no debe hacer Claude.

---

### 10.2. Qué no debería incluir

Evitar:

- documentación larguísima de negocio;
- APIs completas;
- manuales internos;
- decisiones antiguas;
- ejemplos repetidos;
- documentación duplicada;
- contenido que cambia constantemente;
- información que rara vez se usa.

---

### 10.3. Regla práctica

> Si Claude no necesita leerlo en casi todas las tareas, no debería estar en `CLAUDE.md`.

Lo ideal es que `CLAUDE.md` sea breve y apunte a otros documentos.

Ejemplo:

```md
# Proyecto

Este repositorio contiene [descripción breve].

# Stack

- Frontend: [tecnología]
- Backend: [tecnología]
- Tests: [framework]
- Deploy: [sistema]

# Comandos frecuentes

```bash
npm install
npm run dev
npm test
npm run lint
```

# Convenciones

- Usar TypeScript estricto.
- No introducir dependencias nuevas sin aprobación.
- Mantener componentes pequeños y testeables.
- Usar naming consistente con el proyecto.

# Testing

Para detalles, consultar `docs/testing.md`.

# Arquitectura

Para decisiones de arquitectura, consultar `docs/architecture.md`.

# Restricciones

Claude no debe:
- modificar secretos;
- cambiar variables de entorno sin aprobación;
- instalar paquetes sin justificarlo;
- hacer refactors globales sin plan previo;
- tocar archivos fuera del alcance de la tarea.
```

---

## 11. Documentación modular

La documentación extensa debe vivir fuera de `CLAUDE.md`.

Estructura recomendada:

```txt
docs/
  api.md
  architecture.md
  testing.md
  deploy.md
  security.md
  business-flows.md
  design-system.md
  copy-guidelines.md
  decisions.md
```

Así Claude puede consultar solo lo que necesita.

Ejemplo de prompt:

```txt
Lee CLAUDE.md y, solo si lo necesitas, consulta docs/testing.md. No abras otros documentos.
```

Otro ejemplo:

```txt
Para esta tarea usa únicamente:
- CLAUDE.md
- docs/design-system.md
- src/components/Table/

No revises otros módulos salvo que lo justifiques antes.
```

---

## 12. Planes y TODOs fuera del chat

Los planes importantes deben guardarse en el repo.

Archivos recomendados:

```txt
PLAN.md
TODO.md
docs/decisions.md
docs/implementation-notes.md
```

Esto ayuda a:

- no perder decisiones;
- reducir historial en el chat;
- facilitar handoff entre personas;
- permitir que Claude consulte el estado real;
- evitar repetir contexto en cada sesión.

---

### 12.1. Plantilla de `PLAN.md`

```md
# Plan de trabajo

## Objetivo

[Descripción breve de la tarea]

## Alcance

Archivos o módulos implicados:

- [archivo 1]
- [archivo 2]
- [archivo 3]

## Fuera de alcance

- [lo que no se debe tocar]
- [lo que queda para otra fase]

## Decisiones tomadas

- [decisión 1]
- [decisión 2]

## Pendientes

- [pendiente 1]
- [pendiente 2]

## Validación

- [test o comando]
- [criterio de aceptación]
```

---

### 12.2. Plantilla de `TODO.md`

```md
# TODO

## En progreso

- [ ] [tarea actual]

## Pendiente

- [ ] [tarea pendiente]
- [ ] [tarea pendiente]

## Bloqueado

- [ ] [bloqueo + responsable]

## Hecho

- [x] [tarea completada]
```

---

## 13. `.claudeignore`

Todos los repositorios que usen Claude Code deberían tener `.claudeignore`.

Sirve para evitar que Claude lea, indexe o explore contenido irrelevante o pesado.

Contenido base recomendado:

```txt
node_modules/
dist/
build/
coverage/
logs/
*.log
data/
*.csv
*.tsv
*.xlsx
*.zip
*.tar
*.gz
*.png
*.jpg
*.jpeg
*.gif
*.mp4
*.mov
.env
.env.*
.cache/
.tmp/
.DS_Store
```

En monorepos, plataforma debería mantener una plantilla común para evitar diferencias entre proyectos.

---

## 14. MCP servers

Los MCP pueden aportar valor, pero también pueden aumentar el contexto disponible, el riesgo y el coste.

Por eso, en workspaces de producción solo deberían usarse MCP aprobados.

---

### 14.1. Criterios para aprobar un MCP

Antes de aprobar un MCP, validar:

- qué problema resuelve;
- qué datos expone;
- qué permisos necesita;
- qué coste añade;
- si existe alternativa por CLI;
- si se puede auditar;
- si aporta valor claro al equipo.

---

### 14.2. Priorizar CLI cuando sea suficiente

Si una tarea puede resolverse con CLI, no siempre hace falta un MCP.

Herramientas comunes:

```bash
gh
aws
gcloud
kubectl
docker
npm
pnpm
sentry-cli
```

Regla práctica:

> Si se puede resolver con un comando claro y auditable, priorizar CLI frente a MCP.

---

## 15. Skills corporativas

Las skills son útiles para procesos repetitivos y bien definidos.

Buenos casos de uso:

- deploy;
- smoke tests;
- revisión de PR;
- checklist de release;
- migraciones;
- validaciones de seguridad;
- revisión de accesibilidad;
- generación de changelog;
- validación de documentación.

Deben vivir en:

```txt
.claude/skills
```

---

### 15.1. Reglas para skills

Toda skill corporativa debe pasar por:

- Pull Request;
- revisión por pares;
- aprobación técnica;
- documentación mínima;
- pruebas en entorno no crítico;
- revisión periódica.

No instalar skills externas en producción sin revisión.

---

## 16. Teammates, subagents y agentes

Los agentes son útiles cuando tienen un rol claro.

No se deben lanzar “equipos de agentes” sin control.

---

### 16.1. Buenos roles de agente

Ejemplos:

```txt
logs-agent
tests-agent
docs-summarizer
security-reviewer
migration-checker
release-checker
```

---

### 16.2. Mal uso de agentes

Evitar:

```txt
Lanza varios agentes para revisar todo el proyecto.
```

Evitar:

```txt
Crea un equipo de agentes para encontrar mejoras.
```

Evitar:

```txt
Explora todo hasta que lo resuelvas.
```

---

### 16.3. Regla práctica

Mantener entre 1 y 3 agentes activos como máximo, salvo excepción aprobada.

Cada agente debe tener:

- objetivo;
- alcance;
- límite;
- formato de salida;
- criterio de finalización.

---

### 16.4. Prompt recomendado para subagent

```txt
Actúa como subagent de análisis de logs.

Objetivo:
Encontrar señales relevantes para este error: [descripción].

Alcance:
Revisa solo los logs proporcionados.

Límites:
No hagas hipótesis extensas.
No pidas más contexto salvo que sea imprescindible.

Devuelve únicamente:
- hallazgos relevantes;
- errores detectados;
- posible causa;
- archivos o servicios implicados;
- recomendación;
- próximos pasos.
```

---

## 17. Automatizaciones con API

El uso de API debe reservarse para automatizaciones, pipelines, agentes internos o procesos backend.

No debe usarse como sustituto de licencias personales para trabajo intensivo en IDE.

---

### 17.1. Toda automatización debe tener límites

Configurar siempre:

```txt
max_turns
timeout_minutes
cost_limit_per_run
cost_limit_per_day
cost_limit_per_workspace
```

---

### 17.2. Evitar instrucciones sin límite

Evitar:

```txt
Ejecuta hasta resolver el problema.
```

Mejor:

```txt
Analiza el problema con un máximo de 5 turnos. Si no puedes resolverlo, entrega hipótesis, archivos revisados y próximos pasos.
```

---

### 17.3. Formato recomendado para jobs

```txt
Objetivo:
[qué debe conseguir el agente]

Límite:
- máximo 5 turnos
- timeout 10 minutos
- no abrir archivos fuera de [ruta]
- no modificar código sin aprobación

Salida esperada:
- resumen
- archivos revisados
- hallazgos
- riesgos
- recomendación
```

---

## 18. Monitorización y control de costes

El equipo de Plataforma o Arquitectura debe monitorizar el uso de Claude Code y API.

---

### 18.1. Métricas recomendadas

Revisar:

- consumo por workspace;
- consumo por usuario;
- consumo por modelo;
- uso de Opus;
- uso de Turbo;
- uso de MCP;
- uso de subagents;
- consumo de automatizaciones;
- consumo por proyecto;
- evolución semanal y mensual.

---

### 18.2. Alertas

Configurar alertas por umbral:

```txt
80% del presupuesto mensual
90% del presupuesto mensual
100% del presupuesto mensual
```

---

### 18.3. Medidas si sube el consumo

Si el consumo se dispara, revisar:

- modelos por defecto;
- uso de Opus;
- uso de Turbo;
- sesiones demasiado largas;
- MCP innecesarios;
- agents activos;
- `CLAUDE.md` demasiado grande;
- ausencia de `.claudeignore`;
- automatizaciones sin límites;
- logs o diffs demasiado largos;
- prompts demasiado abiertos.

---

## 19. Prompt caching

El prompt caching ayuda a reducir coste y latencia cuando hay partes del contexto que se repiten.

Para aprovecharlo mejor:

- mantener instrucciones estables;
- evitar cambiar constantemente modelo o modo;
- evitar conectar y desconectar MCP sin necesidad;
- mantener `CLAUDE.md` limpio;
- no cambiar configuraciones en medio de una sesión salvo que sea necesario;
- trabajar por bloques de tarea.

Importante:

> El caché ayuda, pero no sustituye una buena gestión de contexto.

Si la conversación crece demasiado, aunque haya caché, la sesión puede volverse más pesada y menos clara.

---

## 20. Protocolos de uso por tipo de tarea

### 20.1. Tarea pequeña

Ejemplo: cambiar copy, ajustar estilos, renombrar campo.

Usar:

- Haiku o Sonnet;
- effort low;
- archivos concretos;
- sin exploración global;
- sin refactors.

Prompt:

```txt
Necesito hacer un cambio pequeño: [descripción].

Usa effort low.
Revisa solo este archivo:
- [archivo]

No refactorices.
No cambies lógica no relacionada.
Al final dime exactamente qué cambiaste.
```

---

### 20.2. Feature mediana

Ejemplo: modificar una tabla, añadir un flujo, ajustar una pantalla.

Usar:

- Sonnet;
- effort medium;
- plan breve;
- archivos delimitados;
- validación final.

Prompt:

```txt
Necesito implementar esta feature: [descripción].

Usa Sonnet y effort medium.

Revisa:
- [archivo 1]
- [archivo 2]
- [archivo 3]

No abras más archivos sin decirme antes cuáles y por qué.

Primero dame un plan de máximo 5 pasos.
Después implementa.
Al final resume:
- archivos modificados;
- decisiones tomadas;
- tests o validaciones;
- riesgos pendientes.
```

---

### 20.3. Debugging

Usar:

- Sonnet;
- effort medium o high según complejidad;
- hipótesis primero;
- logs filtrados;
- cambios solo después de plan.

Prompt:

```txt
Tengo este bug: [descripción].

Contexto:
[pasos para reproducir]
[error]
[logs filtrados]

Usa Sonnet y effort medium.

Primero identifica hipótesis.
Después dime qué archivos necesitas revisar.
No hagas cambios hasta proponer un plan.
```

---

### 20.4. Arquitectura

Usar:

- Opus si está justificado;
- effort high;
- sin código al inicio;
- comparación de alternativas;
- riesgos;
- recomendación.

Prompt:

```txt
Necesito tomar una decisión de arquitectura sobre: [tema].

Usa Opus solo para esta fase de análisis.
Usa effort high.

No escribas código todavía.

Devuelve:
- contexto del problema;
- alternativas;
- pros y contras;
- riesgos;
- impacto en mantenimiento;
- impacto en seguridad;
- recomendación final;
- próximos pasos.
```

---

### 20.5. Revisión de PR

Usar:

- Sonnet o Haiku según criticidad;
- diff limitado;
- criterios claros;
- salida compacta.

Prompt:

```txt
Revisa esta PR con foco en:
- bugs;
- seguridad;
- tests;
- mantenibilidad;
- consistencia con el proyecto.

No hagas comentarios de estilo menores salvo que bloqueen la calidad.

Devuelve:
- issues críticos;
- issues recomendados;
- preguntas abiertas;
- veredicto final.
```

---

## 21. Antipatrones comunes

### Antipatrón 1: “Mira todo el repo”

Problema:

- consume muchos tokens;
- genera ruido;
- puede distraer a Claude;
- empeora la precisión.

Mejor:

```txt
Empieza por estos archivos. Si necesitas más contexto, dime cuál y por qué.
```

---

### Antipatrón 2: Sesión infinita

Problema:

- mezcla tareas;
- arrastra decisiones antiguas;
- aumenta coste;
- reduce claridad.

Mejor:

```txt
/rename
/clear
```

---

### Antipatrón 3: Pegar logs completos

Problema:

- mucho ruido;
- difícil encontrar lo importante;
- coste alto.

Mejor:

```bash
grep -i "error" app.log | tail -n 50
```

---

### Antipatrón 4: Opus para todo

Problema:

- coste elevado;
- no siempre mejora el resultado;
- puede ser innecesario para tareas normales.

Mejor:

```txt
Sonnet por defecto. Opus solo si hay alto impacto.
```

---

### Antipatrón 5: MCP sin propósito

Problema:

- más herramientas;
- más contexto;
- más superficie de riesgo;
- más coste.

Mejor:

```txt
Usar MCP solo si resuelve un problema claro y está aprobado.
```

---

### Antipatrón 6: Agents sin límite

Problema:

- consumo impredecible;
- ruido;
- exploración innecesaria.

Mejor:

```txt
Un agente, un rol, un límite, una salida compacta.
```

---

## 22. Checklist para desarrolladores

### Antes de empezar

- ¿Estoy usando Sonnet?
- ¿Realmente necesito Opus?
- ¿Turbo está apagado?
- ¿La tarea está bien delimitada?
- ¿Le indiqué a Claude qué archivos revisar?
- ¿Le dije qué no debe tocar?
- ¿Tengo `.claudeignore`?
- ¿El contexto está limpio?
- ¿La sesión corresponde a esta feature?

---

### Durante la tarea

- Pedir plan antes de cambios grandes.
- Usar effort low para tareas mecánicas.
- Usar effort medium para trabajo normal.
- Usar effort high solo si está justificado.
- No abrir todo el repo sin necesidad.
- No pegar logs completos.
- No lanzar agentes sin rol.
- No activar MCP innecesarios.
- Guardar decisiones en archivos del repo.

---

### Al terminar

- Pedir resumen final.
- Actualizar `PLAN.md` o `TODO.md`.
- Ejecutar tests o validaciones.
- Revisar archivos modificados.
- Usar `/rename`.
- Usar `/compact` si se continuará.
- Usar `/clear` si se cambia de tarea.

---

## 23. Checklist para Plataforma / Arquitectura

- Definir modelo por defecto por workspace.
- Evitar Opus como default.
- Mantener Turbo desactivado por defecto.
- Revisar consumo por usuario y workspace.
- Crear plantilla corporativa de `.claudeignore`.
- Crear plantilla base de `CLAUDE.md`.
- Mantener lista blanca de MCP aprobados.
- Revisar skills corporativas por PR.
- Definir límites para agentes API.
- Configurar alertas de presupuesto.
- Revisar mensualmente consumo por modelo.
- Auditar automatizaciones de alto consumo.
- Evaluar herramientas tipo RTK en entornos controlados.

---

## 24. Checklist para equipos IA

- Definir cuándo usar API y cuándo licencia.
- Establecer límites de `max_turns`.
- Establecer timeout por job.
- Usar prompt caching cuando aplique.
- Mantener prompts estables cuando sea posible.
- Evitar prompts enormes con contexto repetido.
- Separar instrucciones permanentes de datos variables.
- Medir coste por ejecución.
- Registrar fallos y reintentos.
- Evitar agentes autónomos sin límite.
- Diseñar salidas compactas.
- Evaluar coste antes de escalar automatizaciones.

---

## 25. Checklist para IT / Seguridad

- Revisar MCP antes de aprobarlos.
- Validar permisos de herramientas externas.
- Evitar exposición de secretos.
- Confirmar que `.env` y credenciales están ignorados.
- Auditar automatizaciones con acceso a datos.
- Revisar logs enviados a modelos.
- Validar uso en entornos productivos.
- Mantener inventario de herramientas conectadas.
- Revisar skills de terceros antes de instalarlas.
- Definir política de datos sensibles.

---

## 26. One-pager para pegar al final de la wiki

### Ahorro de tokens en Claude Code

Usa Claude Code con intención:

- Sonnet por defecto.
- Haiku para tareas simples.
- Opus solo para arquitectura, incidentes o decisiones críticas.
- Turbo apagado salvo urgencia o demo.
- Nueva feature = nuevo contexto.
- Usa `/rename` al cerrar una tarea.
- Usa `/clear` al cambiar de feature.
- Usa `/compact` con instrucciones claras.
- No trabajes todo el sprint en una sesión.
- No pidas “revisa todo el repo”.
- Indica archivos concretos.
- Si Claude necesita más archivos, que lo justifique.
- Mantén planes en `PLAN.md` o `TODO.md`.
- Mantén `CLAUDE.md` breve.
- Usa documentación modular en `/docs`.
- Configura `.claudeignore`.
- No pegues logs completos.
- Usa salidas compactas de terminal.
- No instales MCP sin aprobación.
- No lances agentes sin rol y sin límites.
- Toda automatización debe tener `max_turns`, timeout y límite de coste.

Regla final:

> El mejor ahorro no es usar menos Claude Code, sino hacer que Claude lea menos ruido y más contexto útil.

---

## 27. Plan de adopción recomendado

### Fase 1: Base mínima

Aplicar en todos los repos:

- `CLAUDE.md` breve;
- `.claudeignore`;
- plantilla de prompts;
- regla de Sonnet por defecto;
- checklist de sesión.

---

### Fase 2: Control de uso

Aplicar en workspaces:

- monitorización por usuario;
- alertas de consumo;
- revisión de uso de Opus;
- revisión de Turbo;
- revisión de MCP activos;
- límites para automatizaciones.

---

### Fase 3: Optimización avanzada

Evaluar:

- skills corporativas;
- subagents especializados;
- herramientas tipo RTK;
- hooks de preprocesamiento;
- dashboards de coste;
- plantillas por tipo de proyecto;
- políticas por equipo.

---

## 28. Criterio final

Una sesión eficiente de Claude Code debería cumplir esto:

- tiene un objetivo claro;
- usa el modelo correcto;
- tiene contexto limitado;
- lee solo archivos necesarios;
- evita terminal output excesivo;
- guarda decisiones fuera del chat;
- usa herramientas aprobadas;
- termina con resumen, validación y limpieza.

Si una sesión no cumple esto, probablemente está gastando más tokens de los necesarios.
