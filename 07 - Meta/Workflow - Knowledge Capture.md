# Knowledge Capture Workflow

## Cómo alimentar a la IA con tu código

Cuando termines un módulo, feature o proyecto, solo dime:

> "Escanea `Nombre-Proyecto` y extrae lo nuevo que aprendí"

Yo reviso el repo, comparo con lo que ya hay en `03 - Knowledge/`, y extraigo solo lo nuevo.

## Reglas del juego
1. **Tú avisas** — cuando algo está listo para extraer
2. **Yo escaneo** — reviso el proyecto, extraigo patrones, APIs, configuraciones
3. **Lo estructuro** — creo notas en `03 - Knowledge/` organizadas por dominio
4. **Tú validas** — si algo no sirve, lo borras o me dices que lo ajuste

## Lo que suelo extraer
- Endpoints de API y payloads
- Fragmentos de código reutilizables
- Configuraciones de deploy/infra
- Patrones y arquitectura
- Comandos y utilities
- Lecciones aprendidas (bugs, soluciones)

## Tips para mejores resultados
- Usa nombres descriptivos en commits y PRs
- Deja READMEs o notas en el repo si hay contexto importante
- Si algo es experimental y no quieres que lo extraiga, dímelo

## Template para el mensaje
```
Escanea [nombre-proyecto]
Enfoque en: [APIs / patrones / config / snippets / etc]
Ignorar: [lo que no quieras extraer]
```
