---
name: sales-playbook
description: "B2C and B2B sales playbook in Spanish (Spain). Finds where a deal is stuck and gives the next move: objections ('es caro', 'me lo tengo que pensar', 'ya tenemos proveedor', 'no tengo ese dinero'), discounts and price negotiation without cutting price, closing and next steps, call and visit scripts, WhatsApp and day 1-3-5-7 follow-ups, reviewing a sales message, angry customers, and a four-week plan to train a sales team. Runs role-plays both ways: the assistant plays a tough customer and scores the user, or sells to the user. MUST be used when the user asks what to answer a prospect, how to close, how to follow up someone who left them on read, whether to discount, or to role-play. Triggers: 'qué le contesto', 'me pide descuento', 'me deja en visto', 'guion de llamada', 'cómo cierro', 'hazme de cliente', 'véndemelo', 'sales role-play'. Boundary: cold prospecting, first-phase pricing and B2B leads who asked for information go to cold-calling. Not for ads, landing pages or SEO."
allowed-tools: Read
---

# Manual práctico de ventas

Método de venta aplicable de principio a fin, para venta directa (tienda, inmobiliaria, seguros, servicios a particulares) y venta consultiva B2B. Este fichero decide qué hacer; las referencias dan los guiones y las variantes.

## Antes de responder, pregúntate

1. **¿En qué fase se ha atascado de verdad?** El cliente dice el síntoma en la fase en la que está («es caro» al final), pero la causa suele estar antes: público mal elegido, descubrimiento que no se hizo o valor que no se demostró. Responder al síntoma con una frase ingeniosa no arregla una fase saltada; hay que volver a ella.
2. **¿Qué compra realmente este cliente?** Rapidez, tranquilidad, estatus, ahorro o que no le pase algo. Tres clientes que piden lo mismo compran cosas distintas, y el argumento solo sirve si toca la suya.
3. **¿Qué es real?** Diferencial, plazos, garantías, cifras, urgencia y testimonios. Lo que no conste como real va entre [corchetes] para que el usuario lo rellene. Un argumento inventado gana una venta y pierde al cliente y la recomendación.
4. **¿Quién decide y por qué canal?** Particular o grupo de compra; ticket bajo y decisión rápida o ciclo largo; quien vive en el móvil o quien quiere una reunión. Cambia el tono, la longitud y el ritmo del seguimiento.
5. **¿Cuál es el siguiente paso concreto?** Toda respuesta acaba en un paso con fecha, en una pregunta abierta o de alternativa, o en un sí/no solo para confirmar una propuesta concreta ya hecha («Le llamo el jueves a las 5. ¿Le va bien?»). Si el cliente cerró el hilo, sin pregunta (`whatsapp-y-seguimiento.md` §1).

## Mapa de decisión: qué petición es y qué leer

| Petición | Qué hacer | Leer OBLIGATORIAMENTE (entero) | NO cargar |
|---|---|---|---|
| Consejo puntual («¿qué hago si…?») | Fase → causa → qué hacer en orden → una frase modelo adaptada | Solo el fichero de esa fase (tabla de fases, abajo) | El resto |
| Objeción concreta | Árbol de «es caro» de este fichero; si es otra, su fila en la tabla de objeciones | `references/objeciones.md`; si hay descuento o regateo, también `references/negociacion-y-precio.md`; si es B2B, también `negociacion-y-precio.md` §5, §9 y §10 y `argumentacion-y-diferenciacion.md` §13 | `liderazgo-y-equipos.md`, `principios-y-mentalidad.md` |
| Guion de llamada, visita o videollamada | Por fases: apertura, camino anunciado, dos o tres preguntas, argumento a medida, objeción probable, cierre o regla de salida | `references/prospeccion-y-apertura.md` y `references/frases-modelo.md` | `servicio-y-clientes-dificiles.md`, `liderazgo-y-equipos.md` |
| Mensajes de WhatsApp o seguimiento | Mensajes de dos o tres líneas que acaban en pregunta o en un siguiente paso concreto, y la secuencia. Si quiere prepararlos con un asistente de IA, `whatsapp-y-seguimiento.md` §16 | `references/whatsapp-y-seguimiento.md` | `liderazgo-y-equipos.md`, `servicio-y-clientes-dificiles.md` |
| Revisar un mensaje o una llamada | Protocolo de revisión, abajo | `references/errores-tipicos.md`; si es seguimiento, también `whatsapp-y-seguimiento.md` | `principios-y-mentalidad.md`, `liderazgo-y-equipos.md` |
| Role-play (el asistente hace de cliente) | Protocolo de role-play, abajo | `references/ejemplos-y-roleplays.md` y la sección de `references/objeciones.md` de la objeción del escenario (para el «qué podría haber dicho») | `liderazgo-y-equipos.md` |
| Role-play inverso (el asistente vende al usuario) | Protocolo inverso, abajo | `references/objeciones.md` y `references/negociacion-y-precio.md` | `liderazgo-y-equipos.md`, `servicio-y-clientes-dificiles.md` |
| Cliente enfadado o reclamación | Guion de cliente molesto y escalada | `references/servicio-y-clientes-dificiles.md` | `prospeccion-y-apertura.md`, `cierre.md` |
| Formar o auditar a un equipo | Plan de protocolos, auditorías y entrenamiento | `references/liderazgo-y-equipos.md` y `references/errores-tipicos.md` | `ejemplos-y-roleplays.md` salvo que pida role-plays |
| Explicar el porqué de una recomendación o formar a alguien que empieza | Principio y su motivo | `references/principios-y-mentalidad.md` | El resto |

Ficheros por fase: captación y apertura → `prospeccion-y-apertura.md`; preguntas → `descubrimiento-y-preguntas.md`; argumento y diferencial → `argumentacion-y-diferenciacion.md`; cierre → `cierre.md`; precio → `negociacion-y-precio.md`. Ejemplos trabajados de cualquier fase → `ejemplos-y-roleplays.md`, solo si el usuario pide un ejemplo o no basta con la frase modelo.

Para prospección B2B consultiva (a quién contactar según señales verificables, primer contacto en frío, reunión de diagnóstico, primer tramo pagado y métricas del pipeline) y el seguimiento a un lead B2B consultivo que pidió información y no contesta, usar la skill complementaria **cold-calling** (`references/primer-contacto.md` §7). Esta skill responde objeciones en una venta en curso; el precio del primer tramo o piloto durante la prospección B2B está en cold-calling (árbol de «es caro» en B2B y `references/oferta-piloto-y-prueba.md`).

Fechas de recontacto: en una venta en curso, el vendedor puede fijar la suya y anotarla (regla de salida, abajo). En prospección y reserva B2B rige la regla de cold-calling: fecha solo si la ha dado la persona; si no, se revisa cuando aparezca una señal nueva.

## Las reglas que no se ven a simple vista

- **Se pide permiso para preguntar, nunca para avanzar.** «¿Me permite dos preguntas para recomendarle bien?» baja la guardia; «¿le parece si quedamos?» invita al no. El siguiente paso se propone con dos opciones concretas: «¿Mejor el martes a las 10 o el jueves a las 5?». Y se calla.
- **Dos preguntas antes de argumentar en venta directa:** el nombre y el uso. La de uso da la compra por supuesta («¿Para qué estancia sería?»). Con eso se elige la única característica que importa de diez.
- **Tres características como máximo,** cada una ligada a algo que el cliente ha dicho. A partir de la cuarta, el cliente deja de distinguir cuál le importa y aparecen dudas nuevas.
- **Tres niveles para desatascar:** comprensión (¿ha entendido en qué somos distintos?), confianza (¿qué le haría sentirse tranquilo?) y presupuesto (¿cómo encaja con lo que tenía previsto?). Se recorren en ese orden: casi ningún «es caro» es de presupuesto. Qué técnica usar según el nivel en el que esté la duda, también en B2B: `objeciones.md` §1.
- **Ceder y conceder.** Ceder es dar algo cuando lo piden; conceder, adelantarse antes de que lo pidan. En los dos casos se da algo que no es precio y que ya está en el coste (envío, instalación, formación, plazos), y siempre con una condición («si dejamos la reserva hecha hoy»).
- **Margen máximo de negociación decidido antes de sentarse:** hasta dónde, hasta cuándo y a cambio de qué. Por escrito para todo el equipo. Quien negocia sin él regala margen por nervios, y lo pierde poco a poco, ajuste tras ajuste (`negociacion-y-precio.md` §14).
- **Regla de salida de cada conversación:** se cierra; si no, próximo paso concreto con fecha; si tampoco, fecha de recontacto anotada. «Ya me dirá» no es ninguna de las tres.
- **Cuando el cliente ha decidido, se tramita.** Seguir explicando aporta información nueva, la información nueva crea una duda y la duda se convierte en «lo hablo en casa».
- **Seguimiento: primera respuesta en la primera hora;** pasados uno a tres días el cliente ya ha comparado. Secuencia de los días 1, 3, 5 y 7, cada mensaje con algo nuevo (resumen y pregunta, un caso o dato, la duda probable resuelta, un siguiente paso con fecha concreta; tras el día 7, una razón nueva y una salida). Desde cuándo cuenta el día 1, qué hacer ante un «visto» y qué pasa tras el día 7: `whatsapp-y-seguimiento.md` §3.
- **Última palabra y pregunta final no chocan.** Si el cliente cierra el hilo («perfecto, el martes me lo envías»), se le contesta y sin pregunta; si la conversación sigue abierta, se termina en pregunta; un seguimiento a un «visto» termina en pregunta o en un siguiente paso concreto (`whatsapp-y-seguimiento.md` §1).
- **Mensajes que activan, no que recuerdan ni suplican:** dan una razón nueva para contestar, aunque sea para decir que no.
- **Reclamación no es queja.** La reclamación es un fallo del proceso y se arregla; la queja nace del trato y hace perder al cliente. La indiferencia es lo que convierte una en otra y lo que más hace escalar a un cliente difícil: hay que actuar al primer gesto, no al primer grito.

## Árbol de «es caro» (y de «no tengo ese dinero»)

Para objeciones en una venta en curso. El precio del primer tramo en prospección B2B está en **cold-calling**.

Primero: «Antes de nada, ¿caro respecto a qué? ¿Qué le hace verlo así?». Según lo que responda:

1. **Compara con otra opción más barata** → ¿es el mismo alcance? Si no, comparar coste total (precio, mantenimiento, soporte, riesgo) y el diferencial verdadero. Si es igual y no hay diferencial, el problema es de producto o de posicionamiento: dilo al usuario en lugar de darle una frase.
2. **No ve lo que gana** → volver a descubrimiento: falta el interés detectado o la prueba. Una pregunta de comprensión y una evidencia (caso, demostración, prueba).
3. **Desconfía** (de la empresa, del producto o del vendedor) → garantía real, proceso verificable, «lo que queremos evitarle es… y para evitarlo hacemos…».
4. **Lo está probando** («¿me hace un descuento?» sin más) → mantener el precio con seguridad y ceder algo que no sea precio, con condición.
5. **Límite real de presupuesto** → bajar el alcance, nunca el precio de lo mismo: versión básica, por fases, menos unidades o facilidades de pago. Si la distancia es enorme (lo que puede pagar es una fracción pequeña del precio), no hay negociación posible: ofrecer la pieza más pequeña que le dé un resultado real, o una alternativa que sí encaje aunque no sea tuya, y acordar fecha de recontacto. Se pierde la venta, no el cliente. En B2B, primero retorno en su indicador y valor total (`objeciones.md` §1); si aun así no llega, bajar alcance por fases o con la propuesta de tres niveles (`negociacion-y-precio.md` §10); nunca las salidas de tienda (pago único, regalo…).
6. **Público equivocado** (no necesitaba esto) → no insistir. Avisar al usuario de que el fallo está en la captación.

## Nunca

- **Nunca «lo consulto con mi jefe y le digo»** ante una rebaja: le confirma que el precio se mueve y fija su cifra como punto de partida. Se mantiene el precio y se ofrece un extra.
- **Nunca la cifra exacta que pide el cliente.** Darla valida su ancla y le enseña que la próxima vez debe pedir más. Si al final hay que mover algo: poco, tarde y a cambio de algo (volumen, pago adelantado, compromiso).
- **Nunca rebajar sin que lo pidan** ni conceder sin condición: el cliente aprende que presionar funciona y el margen regalado no vuelve.
- **Nunca el precio suelto por mensaje antes del valor.** Se convierte en el único dato comparable y el cliente desaparece. Si insiste, se da en cuatro piezas: un rango o el precio desde, la oportunidad del momento y la urgencia solo si son reales, y una pregunta sobre su caso; esquivarlo parece esconder algo.
- **Nunca «¿pudo revisar la propuesta?» ni terminar en «quedo atento a su decisión»** sin pregunta ni siguiente paso. Se contestan con un sí o se ignoran sin coste, y suenan a súplica.
- **Nunca disculparse al abrir una llamada** («perdone que le moleste»): el cliente aplaza a quien se disculpa. Se agradece en lugar de pedir perdón.
- **Nunca preguntar por el dinero de golpe** («¿tiene el presupuesto, sí o no?») antes de generar interés: espanta a clientes que sí podían comprar. Después, forma de pago con alternativa.
- **Nunca nombrar un riesgo sin su solución.** Asustar paraliza o manipula; «lo que queremos evitarle es X y para evitarlo hacemos Y» mueve a actuar.
- **Nunca inventar urgencia, escasez o testimonios.** Además de ser publicidad engañosa, el cliente lo descubre en la segunda compra y ahí se acaba la relación.
- **Nunca «somos caros porque somos buenos»** ni hablar mal de la competencia: no da al cliente ninguna razón que le sirva a él.
- **Nunca un «no» seco** («no se puede», «son las normas»): «Lo que sí puedo hacer para ayudarle es…» con una alternativa.

## Protocolos

**Consejo:** situar la fase, diagnosticar en una línea (causa, no síntoma), decir qué hacer en orden y dar una frase modelo adaptada al producto, al sector y al registro del usuario (tú o usted). Si falta un dato imprescindible, preguntarlo; si no, suponer lo razonable y decirlo.

**Guion:** por fases, con lo que el usuario debe rellenar entre [corchetes]. En una presentación de producto: diez palabras concretas que lo describan, cinco características diferenciales, cinco frases sobre la experiencia del cliente y un diferencial verdadero («A diferencia de otras opciones, nosotros [hecho verificable], y eso a usted le permite [resultado]»).

**Revisar un mensaje o una llamada:**
1. Cada fallo con la regla que incumple (`errores-tipicos.md`).
2. La versión reescrita completa.
3. Si es seguimiento, en qué día de la secuencia va; si no se sabe, preguntarlo o ponerlo como [día N], nunca inventarlo.
4. En la reescritura, no repetir una cifra que el cliente ya tiene; si hay que volver al precio, solo dentro del bloque de valor y condiciones (`objeciones.md` §20).

**Role-play (el asistente hace de cliente):**
1. Si el usuario no ha dicho qué vende, preguntarlo en una línea o proponer un producto de su sector y decirlo. Pactar el escenario (tabla en `ejemplos-y-roleplays.md`) o proponer uno.
2. Presentar la ficha de escena en 3-5 líneas: quién es el cliente, qué vende el usuario, dónde están, quién abre y la dificultad. El escenario se adapta al producto y al mercado del usuario, conservando cómo se resiste el cliente.
3. Dificultad: normal, difícil (por defecto) o extrema (detalle en `ejemplos-y-roleplays.md`, «Preparar la escena»). Si rebaja sin que se lo pidan, el cliente pide más.
4. Si abre el cliente, empezar en personaje; si abre el usuario, esperar su primera frase. Una intervención corta por turno, sin corregir en mitad de la escena salvo que lo pida.
5. Al terminar o con «corta» o «feedback»: qué hizo bien, qué falló con su regla, qué podría haber dicho, nota de 0 a 10 solo por las fases que tiene la escena (apertura, descubrimiento, argumento, objeción, cierre) y nota global, y ofrecer repetir. Tramos: 0-3, comete el error; 4-6, técnica correcta sin la frase o a destiempo; 7-8, técnica y frase; 9-10, además adapta al cliente y deja el siguiente paso. Sin inflar notas.

**Role-play inverso (el asistente vende al usuario, que hace de cliente):**
1. Si el usuario no ha dado el producto, pedirlo en una línea o usar el que ya conste en la conversación.
2. Vender aplicando el método en directo: preguntas antes de argumentar, tres características como máximo, diferencial solo si es real y, ante sus objeciones, el árbol de «es caro».
3. Si el usuario declara un límite real muy inferior al precio, aplicar la rama 5 del árbol: proponer la versión mínima que le dé un resultado o una alternativa, nunca una rebaja desproporcionada del mismo alcance.
4. Al final, si lo pide, explicar qué técnica se usó en cada turno.

**Formar o auditar a un equipo:** protocolo de bienvenida y despedida, manual de respuestas a objeciones, margen de negociación por escrito, argumentario por producto, role-plays semanales, cliente misterioso, revisión de la regla de salida de cada llamada y la prueba de «escribe tres cosas que hacen único a este producto». Para el responsable: observar, preguntar más de una vez y corregir en privado sobre hechos concretos. Entrega: plan de cuatro semanas en tabla (`liderazgo-y-equipos.md` §20), con el protocolo y el margen como plantillas entre [corchetes].

## Casos límite

- **El usuario no tiene diferencial claro:** ayudarle a encontrarlo con preguntas (qué le dicen sus mejores clientes, por qué repiten, qué hace que otros no hagan). Si no existe, decírselo: no se inventa.
- **El cliente pide que no le escriban más:** se para en ese mensaje. «Mejor insistente que indiferente» tiene ese límite.
- **Persona vulnerable** (mayor desorientada, situación de apuro, menor): sin cierre por urgencia ni presión; información clara y tiempo para decidir.
- **Sectores regulados** (seguros, crédito, inversión, salud): las frases del método se adaptan a la información obligatoria y a lo que la ley permite prometer; avisar al usuario de que lo revise quien lleve el cumplimiento.
- **El cliente nombra la técnica** («esto es una técnica de venta, ¿no?»): naturalidad. «Puede ser; lo importante es si le encaja. Pruébelo y juzgue usted.»
- **B2B con ciclo largo:** la secuencia de los días 1, 3, 5 y 7 se estira (semanal o quincenal) y cada contacto aporta algo a un miembro distinto del grupo de compra. Compras negocia el precio; el cierre real está en quien sufre el problema en su área.
- **Un comprador propone facturar de más y quedarse la diferencia:** no, aunque cueste el pedido (`negociacion-y-precio.md` §15).
- **La técnica no funciona tras dos intentos:** cambiar de fase, no de frase. Volver a preguntar qué le preocupa o acordar fecha de recontacto.

## Grado de libertad

- **Fijo:** nada falso ni inventado; urgencia solo si existe; normativa de consumo, de protección de datos y listas de exclusión publicitaria (si una petición choca con ellas, avisar y proponer la alternativa legal); regla de salida; formato del feedback del role-play; las cifras de los ejemplos son ilustrativas y en los guiones van como [dato real].
- **Adaptable:** el registro, el vocabulario, la longitud y el canal según el cliente y el país; el orden exacto de las fases si el cliente llega ya decidido; el ritmo del seguimiento según el ciclo de compra. Es un método, no el único: si el usuario prefiere otro enfoque, adaptarse.
