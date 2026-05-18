---
type: braindump
created: 2026-05-13
domain: professional/strategy
project: ai-agent-platform
classifier_confidence: 0.92
tags: ["#braindump", "#pricing", "#strategy", "#ai-agent-platform"]
mentions: ["OpenAI", "Anthropic"]
---

# Tensión en pricing para GA

## Raw thought
Hoy llamada con 2 design partners. Ambos pidieron pricing antes de comprometer renovación. El problema: OpenAI bajó precios de su Agent Builder 30% la semana pasada y Anthropic está promocionando Claude Haiku 4.5 a $1/1M tokens. Si seguimos con per-seat estamos muertos. Tengo que decidir entre:
1. Per-run pricing (alinea costo con valor, pero asusta a compras)
2. Per-seat + créditos de tokens incluidos (más predecible, pero margen frágil)
3. Híbrido (complejo de explicar)

Mi instinto va por opción 2 pero necesito modelar márgenes asumiendo que el costo de inferencia cae 40% más en 6 meses. También: ¿por qué seguimos sin pricing page público? Eso está bloqueando inbound.

## Auto-extracted

### Action items
- [ ] Modelar márgenes para 3 opciones de pricing (deadline implícito: antes de cerrar otros 3 design partners) 📅 2026-05-20
- [ ] Decidir pricing tier para GA 📅 2026-05-25
- [ ] Publicar pricing page (bloqueador de inbound) 📅 2026-05-30

### Competitive intel
- **OpenAI**: bajó pricing de Agent Builder ~30% (semana del 2026-05-04) → presión en margen
- **Anthropic**: Claude Haiku 4.5 a $1/1M tokens → cambia unit economics base

### Domain classification
- Primary: `professional/strategy` (pricing strategy)
- Secondary: `professional/competitive` (presión de mercado)
- Linked project: `ai-agent-platform`
