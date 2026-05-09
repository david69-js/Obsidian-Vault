# 🧠 Second Brain for Developers

> Cómo convertir Obsidian en tu sistema de conocimiento técnico perpetuo.

## Principios

### 1. Atómico
Una nota = un concepto, un snippet, un bug, un patrón. No mezcles.

### 2. Conectado
Cada nota tiene `## Related` con links a otras notas. Sin notas huérfanas.

### 3. Evolutivo
Las notas se refinan con el tiempo. Vuelve, actualiza, expande. No busques perfección inicial.

### 4. Buscable
Usa tags consistentes (`#type/concept`, `#type/debug`, `#tech/react`) y naming predecible.

---

## Flujo de Captura

```
Descubrimiento → Captura rápida → Refinamiento → Conexión → Uso
```

### 1. Descubrimiento
Cuando resuelves un bug, aprendes un patrón, o encuentras un comando útil.

### 2. Captura Rápida
Crea la nota con el template adecuado (Cmd/Ctrl + P → "Template: ..."). Solo lo esencial.

### 3. Refinamiento
Completa la nota cuando tengas contexto. Añade ejemplos, código, referencias.

### 4. Conexión
Linkea a notas relacionadas en `## Related`. Añade la nota al MOC de su tecnología.

### 5. Uso
Cuando enfrentes el mismo problema, busca en tu vault antes de Google/Slack.

---

## Workflow: Bug → Debug Note

1. Encontraste un bug y lo resolviste
2. `Ctrl/Cmd + P` → Insert Template → `Debug`
3. Llena: Symptoms, Root Cause, Solution, Prevention
4. Tags: `#type/debug #tech/<tech>`
5. Linkea al projecto (`[[01 - Projects/ProjectName]]`)
6. Si es recurrente, añádelo a un "Common Issues" checklist

## Workflow: Proyecto → Conocimiento General

1. Terminaste una feature o módulo
2. Pregúntate: "¿Qué aprendí que pueda reutilizar?"
3. Extrae patrones, snippets, configuraciones a `03 - Knowledge/`
4. En el project note, añade link en "Extracted Knowledge"
5. El project note queda como contexto; el conocimiento vive en Knowledge

---

## Dashboard Sugerido (Home.md)

```markdown
## 🎯 Current Focus
- `[[Learning Path - React 2026]]`
- `[[Project Note]]` — active project

## 📝 Recent Knowledge
```dataview
TABLE type, tech, file.cday AS "Created"
FROM "03 - Knowledge"
SORT file.mtime DESC
LIMIT 10
```

## 🐛 Open Bugs
```dataview
TABLE tech, created AS "Reported"
FROM #type/debug AND -#status/solved
SORT created DESC
```
```

---

## Tags System

### Por Tipo
| Tag | Template | Descripción |
|-----|----------|-------------|
| `#type/concept` | Concept | Teoría fundamental |
| `#type/snippet` | Snippet | Código reutilizable |
| `#type/debug` | Debug | Bug + solución |
| `#type/architecture` | Architecture | Diseño de sistemas |
| `#type/command` | Command | Comandos útiles |
| `#type/pattern` | Pattern | Patrones de diseño |
| `#type/performance` | — | Optimización |
| `#type/deploy` | — | Deployment/CI-CD |
| `#type/best-practice` | — | Buenas prácticas |

### Por Tecnología
`#tech/shopify` · `#tech/react` · `#tech/laravel` · `#tech/linux` · `#tech/javascript` · `#tech/css` · `#tech/api`

### Por Estado (Debug)
`#status/solved` · `#status/partial` · `#status/open`

---

## Cómo mantenerlo a largo plazo

### Weekly Review (Friday, 15 min)
- Revisa notas creadas esta semana
- Añade links faltantes
- Marca debugs como `#status/solved`
- Archiva proyectos completados → `06 - Archive`

### Monthly Deep Clean (1hr)
- Fusiona notas duplicadas
- Refina MOCs
- Actualiza templates si es necesario
- Revisa `#status/open` debugs

### Quarterly Audit (2hrs)
- ¿Las categorías aún funcionan?
- ¿Hay nuevas tecnologías que añadir?
- ¿El sistema sigue siendo fácil de usar?
- Ajusta si sientes fricción
