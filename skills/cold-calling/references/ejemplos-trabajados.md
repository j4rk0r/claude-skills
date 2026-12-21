# Ejemplos trabajados

Empresas, personas y datos ficticios e ilustrativos. En un caso real, todo dato va como [dato real] hasta que el usuario lo confirme.

## Ejemplo 1 · Demanda expresa (agencia de desarrollo)

**Señal:** una distribuidora de material eléctrico publica en un portal de proveedores que busca empresa para conectar su tienda en línea con su programa de gestión. Publicado hace 9 días, sigue abierto, admite proveedores de todo el país.

**Notas:**
1. Hecho: petición publicada el [fecha] en [portal]; requisito: sincronizar stock y pedidos.
2. Le importa a: responsable de operaciones (firma la petición).
3. No sabemos: qué programa de gestión usan, si ya tienen presupuestos, plazo.
4. Por qué conocerse: el usuario ha conectado [dato real: integraciones parecidas].

**Correo (borrador):**
> Asunto: Sincronización de stock entre la tienda y la gestión
>
> Hola, [nombre]:
>
> He visto vuestra petición en [portal] para conectar la tienda en línea con el programa de gestión, sobre todo stock y pedidos. ¿Sigue abierta?
>
> No sé qué programa usáis ni si ya tenéis propuestas. Nosotros hemos hecho [dato real: integración comparable] y quizá os ahorre una vuelta comentar qué suele complicarse en estos casos.
>
> ¿Os encaja una llamada de 20 minutos el [día] o el [día]?

Por qué así: no le explica su problema; pregunta si sigue abierto; dice lo que no sabe; propone conocerse, no un entregable.

## Ejemplo 2 · Riesgo no reconocido (llamada en frío)

**Señal:** la web de una clínica dental funciona con un gestor de contenidos cuya rama ya no recibe actualizaciones de seguridad oficiales según la página del propio proyecto. Comprobado el [fecha].

**Notas:**
1. Hecho: versión [x], fuera de soporte oficial desde [fecha], según [fuente].
2. Le importa a: gerencia (la web recoge citas).
3. No sabemos: si tienen soporte extendido, si su proveedor tiene un plan, si hay parches aplicados.
4. Por qué conocerse: el usuario mantiene webs con citas en línea [dato real].

**Llamada (primeros 30 segundos):**
> Hola, [nombre], soy [nombre] de [empresa]. Le llamo porque revisando webs con citas en línea he visto que la vuestra usa una versión de [gestor] que, según su web oficial, ya no recibe actualizaciones de seguridad. Desde fuera no puedo saber si tenéis soporte aparte o un plan con vuestro proveedor. ¿Lo tenéis previsto?

**Si responde «lo lleva nuestro proveedor»:** «Perfecto, entonces lo tenéis cubierto. Si en algún momento queréis contrastarlo, aquí estamos.» Y reserva, sin seguimiento salvo señal nueva.

Qué no se dice: «vuestra web es vulnerable», «podríais perder los datos de pacientes», «os hago una auditoría gratis».

## Ejemplo 3 · Revisión de un mensaje

**Original:**
> Hola, somos una agencia líder con más de 10 años de experiencia. Hemos analizado tu web y podría mejorar mucho. Nuestros clientes aumentan un 40 % sus ventas. ¿Te preparo una auditoría gratuita sin compromiso? ¿Cuándo te va bien? ¿Prefieres llamada o videollamada?

**Fallos:**
- Empieza por el remitente, no por su caso.
- «Podría mejorar mucho» sirve para cualquier empresa: prueba del nombre cambiado.
- «Aumentan un 40 %»: cifra sin datos propios ni contexto.
- Auditoría gratuita: trabajo prometido y valor situado en lo gratis.
- Tres preguntas al final: ninguna se contesta.

**Reescrito:**
> Hola, [nombre]: el formulario de presupuesto de [web] devuelve un error al enviarlo desde el móvil (probado el [fecha] con [navegador]). No sé si os llegan por otra vía. ¿Lo sabíais?

## Ejemplo 4 · De la reunión al primer tramo

**Reunión con una asesoría** que quiere «una aplicación para clientes». Caso reciente: un cliente envía facturas por correo, alguien las renombra, las sube a una carpeta y avisa por teléfono. Qué no se puede romper: el envío trimestral a la administración. Cómo compran: decide la socia, autoriza el gasto el comité trimestral. Qué permite decidir: ver si el recorrido del cliente sería más simple que el correo.

**Primer tramo propuesto:** prototipo navegable del envío de facturas por el cliente y documento técnico con roles, estados, notificaciones y excepciones. Lo valida la socia con dos clientes reales. No incluye programación. Inversión [dato real], plazo [dato real]. Lo entregado le sirve aunque lo programe otro proveedor.

**Por qué no la propuesta completa:** el comité solo se reúne cada tres meses y no aprobaría una cifra grande sin ver el recorrido; el primer tramo cabe en una decisión de la socia.

## Ejemplo 5 · Lista de prospectos clasificada

| Empresa | Señal | Nivel | Necesidad | Decisión |
|---|---|---|---|---|
| Distribuidora A | Petición pública de integración, hace 9 días | 1 | Expresada | Contactar hoy |
| Taller B | Reseñas recientes quejándose de no poder pedir cita en línea | 2 | Demostrada | Contactar; comprobar si ya lo han cambiado |
| Clínica C | Gestor fuera de soporte oficial | 3 | Inferida | Llamar preguntando qué tienen previsto |
| Hotel D | Web con diseño antiguo | Reserva | Inferida | Buscar evidencia de que les limite |
| Fábrica E | Vacante de desarrollador interno | Reserva | Inferida | No contactar como proveedor; reserva: se revisa si aparece una señal nueva (p. ej., que reconozcan que la vacante lleva meses sin cubrirse) |
