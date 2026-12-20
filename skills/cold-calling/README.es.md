# cold-calling

**[English](README.md)** | **[Español](README.es.md)**

> **La mayoría de las llamadas y correos en frío fallan antes de la primera palabra: van a empresas que no tenían motivo para hablar y empiezan con una frase que serviría para cualquiera.**

cold-calling es un método basado en evidencia para empresas de servicios B2B (agencias, consultoras, desarrollo de software, servicios profesionales) que venden proyectos a otras empresas. Cubre el primer contacto en frío y todo lo que hace que salga rentable: a quién merece la pena contactar, cómo abrir, cómo llevar la reunión de diagnóstico, qué proponer primero y cómo medir el pipeline.

El contenido está en español de España.

## Instalar

```bash
npx skills add j4rk0r/claude-skills@cold-calling --yes --global
```

## Qué cubre

| Paso | Qué obtienes |
|---|---|
| 1. A quién contactar | Escala de señales: demanda expresa > dolor probado > riesgo no reconocido > reserva. Nivel de consciencia frente a sofisticación del mercado. Tres estados del presupuesto |
| 2. Primer contacto | Cuatro notas antes de escribir, entradas según el tipo de señal, los primeros 30 segundos de la llamada, recepción, buzón de voz, correo y LinkedIn |
| 3. Reunión de diagnóstico | Por qué ahora, un caso reciente de principio a fin, qué no se puede romper, cómo compran, qué permite decidir |
| 4. «Es caro» en B2B | Sin presupuesto, otro alcance, valor aún no visible o paso formal de aprobación: cada uno pide una respuesta distinta |
| 5. Oferta y prueba | Resultado, credibilidad, tiempo y esfuerzo; un primer tramo pagado útil aunque el cliente no siga; prototipo → documento técnico → programación |
| 6. Captación | Captar demanda frente a crearla, lead magnets que resuelven una parte real del problema, escalera de valor, una variable cada vez |
| 7. Métricas y seguimiento | Oportunidad con evidencia → conversación → reunión cualificada → alcance propuesto → firmado → cobrado, más coste y horas; cada seguimiento con motivo y fecha |

## Cómo funciona

```
Tú: "¿a quién de esta lista llamo primero?"
        |
        v
Clasifica cada empresa por una señal verificable (fuente + fecha)
        |
        v
Separa la necesidad expresada, la demostrada y la inferida
        |
        v
Escribe la entrada alrededor de una observación comprobable y un paso fácil
        |
        v
Te entrega un borrador. Nunca envía nada en tu nombre
```

## Ejemplos de peticiones

- «Tengo esta lista de 15 empresas. ¿A cuáles llamo primero y por qué?»
- «Prepárame el guion de una llamada en frío a una clínica cuya web usa un gestor sin soporte de seguridad.»
- «Revisa este correo en frío antes de enviarlo: …»
- «Mañana tengo una reunión de diagnóstico con una asesoría que quiere una app. Prepárame las preguntas.»
- «Me dicen que 30.000 € es mucho. ¿Qué primer tramo pagado les propongo?»
- «Monta el cuadro de métricas comerciales de mi agencia.»

## Ética incorporada

- Nada inventado: señales, cifras, casos y plazos tienen que ser reales; las cifras de los ejemplos son ilustrativas y aparecen como [dato real].
- Siempre se distingue la necesidad expresada, la demostrada y la inferida.
- Sin entradas que asusten, sin familiaridad fingida, sin falsa prueba social, sin convertir anécdotas en porcentajes y sin prometer ingresos ni plazos sin datos propios.
- Solo borradores: nada se envía sin tu aprobación expresa, y nada de envíos masivos o automatizados que pongan en riesgo tu cuenta o tu dominio.

## Skill relacionada

**[sales-playbook](../sales-playbook/)** cubre la conversación de venta: respuesta a objeciones con frase modelo, negociación sin rebajar, cierre, secuencias de seguimiento por WhatsApp y role-plays. Usa cold-calling para decidir a quién contactar, abrir, diagnosticar, proponer y medir; usa sales-playbook cuando la conversación ya está en marcha.

## Estructura

```
cold-calling/
├── SKILL.md                      # Suficiente para consultas sencillas
└── references/
    ├── seleccion-y-senales.md
    ├── primer-contacto.md
    ├── reunion-de-diagnostico.md
    ├── oferta-piloto-y-prueba.md
    ├── captacion-y-embudo.md
    ├── metricas-y-seguimiento.md
    └── ejemplos-trabajados.md
```

## Licencia

MIT
