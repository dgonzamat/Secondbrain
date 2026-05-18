---
type: braindump
created: 2026-05-15
domain: professional/competitive
project: ai-agent-platform
classifier_confidence: 0.88
tags: ["#braindump", "#competitive", "#retention", "#dx"]
mentions: ["Cursor", "Linear"]
---

# Lo que Cursor hace bien con retention

## Raw thought
Leí un post de Lenny entrevistando al CPO de Cursor. Tres cosas me quedaron:

1. **Onboarding mide "time to first value" en minutos, no días.** Su métrica norte es "primera edición aceptada en <5min desde signup". Nosotros medimos "primer agente desplegado" pero eso toma horas porque requiere setup de tools.

2. **Telemetría granular del producto en el cliente.** Cada acción que el agente toma envía un evento. Pueden ver exactamente dónde la gente abandona. Nosotros tenemos eventos del backend pero no del UI.

3. **Power users tienen un canal de Slack directo con eng.** No solo customer success — eng. Esto les da feedback rapidísimo.

Linear hizo movimiento sospechoso: lanzaron "AI Project Lead" beta que arma issues desde requerimientos en lenguaje natural. Eso es 30% del use case que vimos en nuestros design partners. Hay que ver hasta dónde llegan.

Idea suelta: ¿y si replicamos el modelo de Cursor de "primera acción exitosa <5min"? Requiere agentes pre-construidos con tools comunes (Slack, email, GH) listos al hacer signup.

## Auto-extracted

### Action items
- [ ] Diseñar "fast path" de onboarding con agentes pre-construidos 📅 2026-05-28
- [ ] Instrumentar telemetría granular en UI (evaluar PostHog session replay) 📅 2026-06-05
- [ ] Investigar profundidad real de Linear "AI Project Lead" beta 📅 2026-05-22

### Competitive intel
- **Cursor**: TTFV <5min como métrica norte; eventos granulares de cliente; Slack directo eng↔power users
- **Linear**: lanzó "AI Project Lead" beta — solapa con 30% de nuestro use case

### Domain classification
- Primary: `professional/competitive`
- Secondary: `professional/product` (onboarding, telemetría)
- Linked project: `ai-agent-platform`
