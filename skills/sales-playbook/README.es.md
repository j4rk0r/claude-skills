# sales-playbook

**[English](README.md)** | **[Español](README.es.md)**

> **«Es caro.» «Me lo tengo que pensar.» «Llámame más tarde.» La mayoría de las ventas no se pierden por el precio, sino por lo que se contesta después.**

sales-playbook es un método de venta de principio a fin pensado para aplicarlo: consejos para cualquier paso de la venta, guiones de llamada y de visita, secuencias de seguimiento por WhatsApp, respuesta a objeciones, cierre, negociación del precio sin rebajar, gestión de clientes difíciles, formación de equipos comerciales, revisión de mensajes y role-plays realistas en los que el asistente hace de cliente exigente y después te puntúa por fases.

El contenido está en español de España y sirve para B2C (tienda, inmobiliaria, seguros, servicios) y para venta consultiva B2B.

Para prospección en frío B2B, ver cold-calling.

## Instalar

```bash
npx skills add j4rk0r/claude-skills@sales-playbook --yes --global
```

## Qué cubre

| Paso | Qué obtienes |
|---|---|
| 1. Atraer y preparar | AIDA con fidelización, captar-retener-recuperar, investigación previa, argumentario de memoria por producto |
| 1b. Que te encuentren | Marca personal que trae contactos, y la llamada entrante: preguntar antes de dar el precio y acabar con cita |
| 2. Primer contacto | En persona, por teléfono, a referidos y para conseguir cita; cómo desactivar el «solo estoy mirando» |
| 3. Descubrir | Dos preguntas antes de argumentar, tres niveles de pregunta (comprensión, confianza, presupuesto), intereses frente a posiciones, mapa del grupo de compra B2B |
| 4. Argumentar | Característica-beneficio-ventaja, diferencial verdadero, riesgo-esfuerzo-resultado, reencuadre, pruebas, B2B en indicadores |
| 5. Objeciones | 27 objeciones con diagnóstico y respuesta modelo, y cómo elegir la técnica según dónde está la duda (comprensión, confianza o presupuesto, B2C o B2B) |
| 6. Cierre | Resumen, dos comprobaciones, cierre por alternativa, urgencia solo si es real, dejar de vender cuando ya ha decidido |
| 7. Negociar | Margen máximo de negociación fijado de antemano, ceder frente a conceder, nunca rebajar de entrada |
| 8. Seguimiento | Responder en la primera hora, secuencia de los días 1-3-5-7, mensajes que activan en lugar de recordar o suplicar |
| 8b. «Visto» y redacción | Qué hacer cuando te dejan en «visto», cuándo un mensaje no debe terminar en pregunta (el cliente cerró el hilo) y cómo redactar mensajes con un asistente de IA en tres niveles |
| 9. Servicio | Reclamación frente a queja, cinco niveles de escalada del cliente difícil, guion para calmar |
| 10. Liderar | Observar y preguntar más de una vez, corregir en privado, cliente misterioso, role-plays semanales, plan de entrenamiento de cuatro semanas |

## Cómo funciona

```
Tú: "me dicen que es caro, ¿qué le contesto?"
        |
        v
Sitúa el paso de la venta (objeción)
        |
        v
Diagnostica la causa, no el síntoma (¿valor? ¿confianza? ¿público equivocado?)
        |
        v
Da los pasos en orden + una frase modelo adaptada a tu producto
        |
        v
Abre una referencia solo si hace falta un guion completo o más variantes
```

## Modos

- **Consejo** — «¿qué hago si…?»: diagnóstico en una línea, pasos y frase modelo.
- **Guion** — llamada, visita, WhatsApp o presentación, con [corchetes] para los datos reales que debes rellenar.
- **Revisión** — pega tu mensaje o la transcripción de una llamada: cada fallo con la regla que incumple y la versión reescrita.
- **Role-play** — el asistente presenta la escena en pocas líneas (cliente, producto, lugar, quién abre y dificultad: normal, difícil por defecto o extrema) y hace de cliente realista que solo cede si aplicas el método. Pide «feedback» y obtendrás qué hiciste bien, qué falló, qué podías haber dicho y una nota de 0 a 10 por cada fase que tenga la escena (apertura, descubrimiento, argumento, objeción, cierre), por tramos fijos (0-3, comete el error; 4-6, técnica correcta sin la frase o a destiempo; 7-8, técnica y frase; 9-10, además se adapta al cliente y deja el siguiente paso).
- **Role-play inverso** — tú haces de comprador («véndemelo») y el asistente te vende aplicando el método; si tu presupuesto queda muy por debajo del precio, baja el alcance en lugar de hundir el precio.
- **Formación de equipos** — plan de cuatro semanas en tabla (objetivo, ejercicio y cómo se mide) con protocolo, manual de respuestas, margen de negociación por escrito, role-plays semanales, cliente misterioso y reglas de seguimiento.

## Ejemplos de peticiones

- «Me dicen que es caro. Vendo reformas de cocina de 12.000 €. ¿Qué le contesto?»
- «Escríbeme la secuencia de seguimiento por WhatsApp para un cliente que pidió presupuesto de un seguro y no contesta.»
- «Hazme de cliente: eres un comprador B2B que me pide un 20 % menos. Al final dame feedback con nota.»
- «Revisa este mensaje antes de enviarlo: …»
- «Quiero formar a mi equipo comercial de cinco personas. Dame un plan de un mes.»

## Ética incorporada

- Nada falso: diferenciales, plazos, garantías, testimonios y cifras tienen que ser reales. Las cifras de los ejemplos son ilustrativas y en los guiones aparecen como [dato real].
- Sin manipulación: urgencia solo si existe, un riesgo siempre con su solución, ninguna presión a personas vulnerables.
- Normativa de consumo y de protección de datos: derecho de desistimiento, transparencia de precios, consentimiento para llamadas y mensajes comerciales, bajas inmediatas.

## Estructura

```
sales-playbook/
├── SKILL.md                      # Suficiente para consultas sencillas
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

## Licencia

MIT
