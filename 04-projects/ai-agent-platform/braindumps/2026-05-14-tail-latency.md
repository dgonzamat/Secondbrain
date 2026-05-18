---
type: braindump
created: 2026-05-14
domain: professional/product
project: ai-agent-platform
classifier_confidence: 0.95
tags: ["#braindump", "#product", "#reliability", "#ai-agent-platform"]
mentions: []
---

# Tail latency en runs largos

## Raw thought
Tres clientes distintos esta semana reportaron que los runs con >5 tool calls se sienten "lentos". P95 está en 28s, P99 en 47s. El P50 está bien (4s). El problema no es el modelo — es nuestra orquestación: estamos haciendo round-trip a la DB después de cada tool result en vez de batch. Engineering dice que arreglarlo toma ~2 sprints porque hay que refactorear el event loop.

Pero acá hay un patrón más grande: los 3 que se quejaron son los que usan más tools (15-30 tools registradas). Son justo los design partners más estratégicos. Si esto no se arregla, no firman renovación.

También: ¿por qué no tenemos un dashboard de latencia por cuenta? Lo estoy descubriendo por anécdotas, no por datos.

## Auto-extracted

### Action items
- [ ] Reunión con eng lead sobre prioridad del refactor de event loop 📅 2026-05-19
- [ ] Pedir a data un dashboard de P50/P95/P99 latency por cuenta 📅 2026-05-21
- [ ] Hacer outreach 1:1 a los 3 design partners afectados antes que escale 📅 2026-05-18

### Competitive intel
*(none)*

### Domain classification
- Primary: `professional/product` (reliability, performance)
- Secondary: `professional/strategy` (retention risk)
- Linked project: `ai-agent-platform`
