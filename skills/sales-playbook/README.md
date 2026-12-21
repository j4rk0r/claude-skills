# sales-playbook

**[English](README.md)** | **[Español](README.es.md)**

> **"It's too expensive." "Let me think about it." "Call me later." Most deals are not lost on price — they are lost on the answer that comes next.**

sales-playbook is an end-to-end sales method you can actually apply: advice for any step of the sale, call and visit scripts, WhatsApp follow-up sequences, objection handling, closing, price negotiation without discounting, service recovery, sales team coaching, message reviews and realistic role-plays where the assistant plays a tough customer and then scores you by phase.

The skill content is written in Spanish (Spain) and works for both B2C (retail, real estate, insurance, local services) and consultative B2B.

For cold B2B prospecting, see cold-calling.

## Install

```bash
npx skills add j4rk0r/claude-skills@sales-playbook --yes --global
```

## What it covers

| Step | What you get |
|---|---|
| 1. Attract and prepare | AIDA plus loyalty, acquire-retain-recover, research before contact, a memorised pitch per product |
| 1b. Be found | Personal brand that brings inbound leads, and the inbound call: ask before quoting a price, end with an appointment |
| 2. First contact | In person, phone, referral and appointment calls, "just looking" defused |
| 3. Discovery | Two questions before pitching, three question levels (understanding, trust, budget), interests over positions, B2B buying-group map |
| 4. Pitch | Feature-benefit-advantage, a true differentiator, risk-effort-outcome angles, reframing, evidence, B2B in KPIs |
| 5. Objections | 27 objections with diagnosis and a model answer, and how to pick the technique by where the doubt is (understanding, trust or budget, B2C or B2B) |
| 6. Close | Summary, two checks, alternative-choice close, real urgency only, stop selling once they decide |
| 7. Negotiate | Maximum negotiation margin set in advance, give vs. concede, never discount first |
| 8. Follow up | Reply within the hour, day 1-3-5-7 sequence, messages that activate instead of remind or beg |
| 8b. Left on read and wording | What to do when you are left on read, when a message must not end in a question (the customer closed the thread), and how to draft messages with an AI assistant in three levels |
| 9. Service | Claim vs. complaint, five-level escalation of a difficult customer, de-escalation script |
| 10. Lead a team | Observe and ask more than once, correct in private, mystery shopping, weekly role-plays, four-week training plan |

## How it works

```
You: "me dicen que es caro, ¿qué le contesto?"
        |
        v
Locates the step of the sale (objection)
        |
        v
Diagnoses the cause, not the symptom (value? trust? wrong audience?)
        |
        v
Gives the steps in order + a model phrase adapted to your product
        |
        v
Opens a reference file only when a full script or more variants are needed
```

## Modes

- **Advice** — "what do I do if…": diagnosis in one line, steps, model phrase.
- **Script** — call, visit, WhatsApp or pitch, with [brackets] for the real data you must fill in.
- **Review** — paste your message or call transcript: each issue with the rule it breaks, then a full rewrite.
- **Role-play** — the assistant sets the scene in a few lines (customer, product, place, who opens, difficulty: normal, hard by default, or extreme) and plays a realistic customer that only softens when you apply the method. Ask for "feedback" to get what worked, what failed, what to say instead and a 0-10 score for each phase the scene has (opening, discovery, pitch, objection, close), using fixed bands (0-3 makes the mistake, 4-6 right technique without the phrase or at the wrong time, 7-8 technique and phrase, 9-10 also adapts to the customer and sets the next step).
- **Reverse role-play** — you play the buyer ("véndemelo") and the assistant sells to you with the method; when your budget is far below the price, it downscopes instead of slashing the price.
- **Team training** — a four-week plan in a table (goal, exercise and how it is measured) with protocol, response manual, written negotiation margin, weekly role-plays, mystery shopping and follow-up rules.

## Example requests

- "Me dicen que es caro. Vendo reformas de cocina de 12.000 €. ¿Qué le contesto?"
- "Escríbeme la secuencia de seguimiento por WhatsApp para un cliente que pidió presupuesto de un seguro y no contesta."
- "Hazme de cliente: eres un comprador B2B que me pide un 20 % menos. Al final dame feedback con nota."
- "Revisa este mensaje antes de enviarlo: …"
- "Quiero formar a mi equipo comercial de cinco personas. Dame un plan de un mes."

## Ethics built in

- Nothing false: differentiators, deadlines, guarantees, testimonials and figures must be real. Example numbers are illustrative and appear as [real data] in scripts.
- No manipulation: urgency only when it exists, a risk is always named together with how to avoid it, no pressure on vulnerable people.
- Consumer and data protection law: right of withdrawal, price transparency, consent for commercial calls and messages, immediate opt-out.

## Structure

```
sales-playbook/
├── SKILL.md                      # Self-sufficient for simple requests
└── references/
    ├── principios-y-mentalidad.md
    ├── prospeccion-y-apertura.md
    ├── descubrimiento-y-preguntas.md
    ├── argumentacion-y-diferenciacion.md
    ├── objeciones.md
    ├── cierre.md
    ├── negociacion-y-precio.md
    ├── whatsapp-y-seguimiento.md
    ├── servicio-y-clientes-dificiles.md
    ├── liderazgo-y-equipos.md
    ├── errores-tipicos.md
    ├── frases-modelo.md
    └── ejemplos-y-roleplays.md
```

## License

MIT
