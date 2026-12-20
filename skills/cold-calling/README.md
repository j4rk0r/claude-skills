# cold-calling

**[English](README.md)** | **[Español](README.es.md)**

> **Most cold calls and cold emails fail before the first word: they go to companies that had no reason to talk, and open with a line that would work for anyone.**

cold-calling is an evidence-based method for B2B service companies (agencies, consultancies, software development, professional services) that sell projects to other companies. It covers the cold first contact and everything that makes it pay off: who is worth contacting, how to open, how to run a discovery meeting, what to propose first and how to measure the pipeline.

The skill content is written in Spanish (Spain).

## Install

```bash
npx skills add j4rk0r/claude-skills@cold-calling --yes --global
```

## What it covers

| Step | What you get |
|---|---|
| 1. Who to contact | Signal ladder: expressed demand > proven pain > unrecognised risk > hold. Buyer awareness vs. market sophistication. Three budget states |
| 2. First contact | Four notes before writing, openers by signal type, cold call first 30 seconds, gatekeeper, voicemail, cold email and LinkedIn |
| 3. Discovery meeting | Why now, one recent case end to end, what must not break, how they buy, what lets them decide |
| 4. "Too expensive" in B2B | No budget, different scope, value not yet visible or a formal approval step: each one needs a different answer |
| 5. Offer and proof | Outcome, credibility, time and effort; a paid first phase useful even if the client stops; prototype → technical document → build |
| 6. Acquisition | Capture vs. create demand, lead magnets that solve a real part of the problem, value ladder, one variable at a time |
| 7. Metrics and follow-up | Opportunity with evidence → conversation → qualified meeting → scope proposed → signed → paid, plus cost and hours; every follow-up with a reason and a date |

## How it works

```
You: "¿a quién de esta lista llamo primero?"
        |
        v
Classifies each company by verifiable signal (source + date)
        |
        v
Separates expressed, proven and inferred need
        |
        v
Writes the opener around one checkable observation and an easy next step
        |
        v
Hands you a draft. It never sends anything on your behalf
```

## Example requests

- "Tengo esta lista de 15 empresas. ¿A cuáles llamo primero y por qué?"
- "Prepárame el guion de una llamada en frío a una clínica cuya web usa un gestor sin soporte de seguridad."
- "Revisa este correo en frío antes de enviarlo: …"
- "Mañana tengo una reunión de diagnóstico con una asesoría que quiere una app. Prepárame las preguntas."
- "Me dicen que 30.000 € es mucho. ¿Qué primer tramo pagado les propongo?"
- "Monta el cuadro de métricas comerciales de mi agencia."

## Ethics built in

- Nothing invented: signals, figures, cases and deadlines must be real; example numbers are illustrative and appear as [real data].
- Expressed, proven and inferred need are always kept apart.
- No fear-based openers, no fake familiarity, no false social proof, no anecdotes turned into percentages, no income or deadline promises without your own data.
- Drafts only: nothing is sent without your explicit approval, and no bulk or automated sending that could put your account or domain at risk.

## Related skill

**[sales-playbook](../sales-playbook/)** covers the sales conversation itself: objection handling with model answers, negotiation without discounting, closing, WhatsApp follow-up sequences and role-plays. Use cold-calling to decide who to contact, open, diagnose, propose and measure; use sales-playbook once the conversation is under way.

## Structure

```
cold-calling/
├── SKILL.md                      # Self-sufficient for simple requests
└── references/
    ├── seleccion-y-senales.md
    ├── primer-contacto.md
    ├── reunion-de-diagnostico.md
    ├── oferta-piloto-y-prueba.md
    ├── captacion-y-embudo.md
    ├── metricas-y-seguimiento.md
    └── ejemplos-trabajados.md
```

## License

MIT
