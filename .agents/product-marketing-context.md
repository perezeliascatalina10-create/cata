# Product Marketing Context — Ofikio

*Last updated: 2026-04-27*
*Repo: github.com/perezeliascatalina10-create/cata*
*Framework: github.com/coreyhaines31/marketingskills*

---

## Product Overview

**One-liner:** El sistema operativo del técnico independiente argentino — agenda, presupuestos, cobros y clientes en un solo lugar, en pesos y desde el celular.

**What it does:** Reemplaza el combo WhatsApp + libreta + Excel + memoria por una app que registra trabajos, genera presupuestos profesionales en PDF (con IA que conoce los precios del mercado argentino), cobra con Mercado Pago, recuerda clientes que se enfriaron y muestra cuánta plata entró este mes.

**Product category:** Field Service Management (FSM) / Software de gestión para profesionales de servicios. Categoría nueva en Argentina con propuesta local — los referentes globales son Jobber, HouseCall Pro y ServiceTitan.

**Product type:** SaaS móvil-primero (Next.js + Supabase). Acceso desde celular sin instalación; funciona como webapp.

**Business model:** Suscripción mensual en pesos, débito automático vía Mercado Pago. Tres planes:
- **Free** — $0/mes — 10 trabajos, 20 clientes, 5 presupuestos/mes, PDF con marca de agua "OFIKIO.COM"
- **Pro** — $19.990/mes — todo ilimitado + IA + Mercado Pago + perfil público + recontacto automático
- **Equipo** — $59.990/mes — Pro + asignación a 2-5 técnicos + reportes por técnico + clock in/out

Sin contratos, sin compromiso anual, cancelación en un clic.

---

## Target Audience

**Target companies:** Técnicos independientes y micro-empresas de servicios (1 a 5 técnicos) operando en Argentina, con clientes B2C (particulares) y B2B chicos (administradores de consorcios, comercios, PyMEs).

**Decision-makers:** El propio técnico/dueño. No hay comité de compra. La decisión la toma él, generalmente después de un evento detonante concreto. En el plan Equipo el dueño decide y los técnicos son usuarios obligatorios.

**Primary use case:** Pasar de "no sé cuánto facturé este mes" a "este mes facturé $X y tengo $Y por cobrar" sin contratar a alguien de admin ni aprender Excel.

**Jobs to be done:**
- Cuando me piden un presupuesto, quiero mandar algo profesional en 5 minutos para que el cliente me elija a mí y no al que mandó PDF con logo.
- Cuando termino un trabajo, quiero que quede registrado solo, para que a fin de mes pueda saber qué cobré y qué no.
- Cuando un cliente no responde un presupuesto, quiero que el sistema le avise por mí, para no perder la venta por olvido.
- Cuando un cliente nuevo me pregunta si tengo referencias, quiero un link con reseñas reales para mandarle.
- Cuando delego un trabajo en un técnico, quiero saber si fue, a qué hora y cuánto demoró, sin tener que llamarlo.

**Use cases:**
- Presupuestar un arreglo en el momento, parado adentro del cliente, con la Kangoo abierta.
- Compartir agenda online con seña por Mercado Pago para que entrenadores y fotógrafos no pierdan turnos por no-shows.
- Recontactar automáticamente a clientes inactivos hace 6+ meses.
- Generar reportes de rendimiento de cada técnico de un equipo de A/C.
- Mostrar perfil público con reseñas a un cliente nuevo antes de la primera visita.

---

## Personas

| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| **Hernán** — Electricista solo, 38, Rosario | Que el esfuerzo del mes coincida con la plata del mes | "A fin de mes laburé como un animal y no sé adónde fue la plata" | Ver tu ingreso real y la plata que ya generaste y no cobraste |
| **Sandra** — Limpieza, 44, GBA | Que la imagen que proyecta esté a la altura del trabajo que hace | Vergüenza al mandar presupuestos en Word de 10 minutos | Verte como empresa, no como particular: PDF con logo + perfil + reseñas |
| **Gustavo** — HVAC, 51, Córdoba, 3 técnicos | Saber qué pasa cuando él no está | "Contraté gente para tener más tiempo. Trabajo igual de duro y encima los superviso" | Plan Equipo: asignás, ves quién está dónde, salís del rol de capataz |
| **Nicolás** — Fotógrafo, 29, CABA, 4.2k seguidores en IG | Convertir el chat de Instagram en factura cobrada | "Me escriben, les respondo, les mando precio, y después no sé qué pasó" | Link de reserva con seña: el negocio cierra mientras vos dormís |
| **Mónica** — Entrenadora, 35, Mendoza | Poder enfermarse o irse sin que se caiga todo | "Me independicé para ser mi propia jefa. Hoy soy la peor jefa que tuve" | Recordatorios, reservas y cobros automáticos: el sistema trabaja por vos |
| **Jorge** — Gasista, 47, Mar del Plata, 20 años de oficio | No volver a perder la oportunidad de su vida por mandar el presupuesto tarde | "Había una empresa que me iba a dar trabajo todos los meses. Llamé tarde. Eso no me lo saco de la cabeza" | Seguimiento automático: el sistema se acuerda de lo que vos olvidás |

**Avatar primario para mensajes top-of-funnel:** Hernán. Es el más representativo del 70% problem-aware del mercado argentino.

---

## Problems & Pain Points

**Core problem:** El técnico argentino corre su negocio con un sistema improvisado (WhatsApp + libreta + memoria + Excel desactualizado) que funciona bien con poco volumen y colapsa silenciosamente cuando crece. El colapso es tan gradual que parece la realidad normal del oficio — no un problema solucionable.

**Why alternatives fall short:**
- **WhatsApp:** está diseñado para conversaciones, no para registros. Los presupuestos se pierden hacia abajo en el chat.
- **Libreta de papel:** no tiene búsqueda, no tiene recordatorios, no se comparte con un ayudante.
- **Excel:** está diseñado para contadores, no para alguien que está parado adentro de un tablero eléctrico. Y se rompe cuando alguien guarda mal el archivo.
- **Jobber / HouseCall Pro / ServiceTitan:** están en dólares, en inglés, pensados para Estados Unidos. El precio sube todos los años, no integran Mercado Pago, no hablan de cómo trabaja realmente un argentino (cobro en efectivo, seña por transferencia, presupuesto en el momento).
- **Apps argentinas genéricas (facturación, CRM):** te piden adaptar tu trabajo a la herramienta. No al revés.

**What it costs them:**
- **Plata directa no cobrada:** trabajos terminados que nunca se facturaron porque "ya me lo pagaron en mano y me olvidé de cargarlo".
- **Presupuestos sin seguimiento:** un electricista típico manda 30+ presupuestos al año sin volver a preguntar. A 25% de cierre y ticket promedio de $180.000 = ~$1.350.000 perdidos al año por una sola persona.
- **Trabajos que perdió ante un competidor "más profesional":** mandar precio por WhatsApp vs. PDF con logo y garantía cambia la decisión del cliente.
- **Tiempo de admin nocturno:** 1 a 3 horas por noche que podrían ser con la familia.

**Emotional tension:** Vergüenza + culpa. El técnico cree que el problema es él ("me falta disciplina, soy desorganizado") y eso lo paraliza. La promesa de Ofikio empieza por desactivar esa culpa: *"No fallaste porque sos desorganizado. Fallaste porque usaste la herramienta equivocada."*

---

## Competitive Landscape

**Direct:** **Jobber, HouseCall Pro, ServiceTitan, FieldPulse, Workiz** — falls short because cobran en USD ($329-449/mes para un equipo chico en Jobber, $10.000/año para 10 usuarios), están en inglés, no integran Mercado Pago, contratos anuales con penalidades, onboarding de meses. *"They used COVID as an excuse to raise prices."* Ningún técnico argentino se ve representado en esos productos.

**Secondary:** **WhatsApp Business + libreta + Excel + memoria** — falls short because no tiene búsqueda, no tiene recordatorios, no genera PDF profesional, no muestra cuánto facturaste, no se comparte con un ayudante, y se cae cuando crece el volumen. Es la solución que el 80%+ del mercado usa hoy. *"Held together with text messages, sticky notes, and memory."*

**Indirect:**
- **Apps de facturación AFIP** (TusFacturas, Tango Gestión, Contabilium) — falls short because están pensadas para contadores, no para campo. No tienen agenda, ni presupuestos visuales, ni IA, ni perfil público. El técnico las abandona después de la segunda semana.
- **Calendly + Stripe + plantillas de Word** — falls short because Stripe no opera en pesos para residentes, Calendly no integra con cobros, y nada se conecta.
- **Plantillas PDF de Word/Canva** — falls short because hay que armarlas a mano cada vez, no quedan archivadas con el cliente, no se le hace seguimiento.

---

## Differentiation

**Key differentiators:**
- **Precio en pesos, fijo, sin sorpresas.** $19.990/mes Pro, sin escalado por usuarios extra, sin módulos ocultos.
- **IA generativa con precios del mercado argentino** (Claude Haiku + catálogo de 212 materiales). El técnico describe el trabajo en texto libre, la IA arma los ítems del presupuesto.
- **Integración nativa con Mercado Pago** para suscripción, cobros y señas de turnos.
- **Diseñado para cómo trabaja un técnico argentino:** efectivo, transferencia, presupuesto en el momento parado en la cocina del cliente, compartido por WhatsApp.
- **Setup en 5 minutos, no en 5 semanas.** Sin onboarding pago. Sin contrato. Sin llamadas de venta.
- **Soporte por WhatsApp con respuesta humana en menos de 24 hs.** No chatbot.

**How we do it differently:** No le pedimos al técnico que cambie cómo trabaja. Capturamos lo que ya hace (mandar precios por WhatsApp, anotar trabajos, cobrar en efectivo) y le agregamos capas de valor automático encima. El presupuesto que mandaba por WhatsApp ahora es un PDF que se guarda solo, con seguimiento. La libreta ahora es una ficha de cliente con historial.

**Why that's better:** Las soluciones existentes piden adaptación; Ofikio invierte la ecuación. Cero curva de aprendizaje. Un técnico de 47 años que nunca usó software de gestión manda su primer presupuesto profesional en menos de 30 minutos.

**Why customers choose us:**
1. Precio que pueden pagar y entender (en pesos, fijo).
2. Hecho para ellos — no para un electricista de Texas.
3. Recuperan plata en el primer mes (presupuestos sin seguimiento que ahora cierran).
4. No los hace sentir tontos.

---

## Objections

| Objection | Response |
|-----------|----------|
| "Es muy caro para lo que facturo" | Si recuperás un solo trabajo de $50k que se te escapaba por mes, ya pagaste 2,5 veces la suscripción. Plan Free para empezar sin riesgo. |
| "No tengo tiempo de aprender una app nueva" | Mandás tu primer presupuesto en 30 minutos o te devolvemos la plata. Si no, seguís con WhatsApp como antes. |
| "Ya probé una app y la abandoné" | Las apps que probaste te pedían adaptar tu trabajo. Ofikio captura lo que ya hacés (mandar precios por WhatsApp, anotar en la libreta) y lo organiza solo. |
| "Mis clientes pagan en efectivo, no van a usar reservas online" | El 80% de tus clientes sigue pagando como antes. La reserva online es para los nuevos — el 20% que hoy se te pierde porque no respondiste a tiempo. |
| "Mi equipo no lo va a usar" | Plan Equipo: el técnico solo abre la app, ve el trabajo asignado, marca completado. Es más fácil que WhatsApp. |
| "Después me suben el precio" | Sin contratos, cancelás en un clic. Si subimos el precio, te quedás con el plan que tenías a tu precio actual. |
| "Lo veo muy gringo / no es para Argentina" | Está en pesos, en español, con Mercado Pago, y la IA conoce los precios del mercado argentino. Hecho en Rosario, no en Silicon Valley. |
| "Ya tengo facturación electrónica con [otro]" | Ofikio no reemplaza tu facturador AFIP. Reemplaza el caos previo (presupuestos, agenda, clientes, cobros pendientes). |

**Anti-persona:** Empresas con 6+ técnicos y procesos formales — necesitan ServiceTitan/Jobber con todos sus módulos. Contadores que solo necesitan facturación electrónica — Ofikio no factura AFIP. Negocios 100% B2B con licitaciones formales — el flujo de Ofikio es para tickets de $20k a $500k, no contratos millonarios.

---

## Switching Dynamics

*Framework JTBD: Push (de la situación actual) + Pull (hacia la nueva) - Anxiety (de cambiar) - Habit (de quedarse) = decisión de switch.*

**Push:**
- Acaba de descubrir que perdió un trabajo importante por no recordar el detalle del presupuesto.
- Acaba de mandar un presupuesto por WhatsApp a un cliente "de nivel" y siente que no quedó bien.
- Su pareja le preguntó cuánto facturó este mes y no pudo responder.
- Contrató un ayudante y ahora gestionarlo le come más tiempo del que ganó.
- Un competidor más joven mandó PDF con logo y le sacó el cliente.

**Pull:**
- Hace clic con la metáfora *"Ofikio es la Kangoo del lado administrativo del negocio"* — visualiza orden, herramientas en su lugar, profesionalismo.
- Ve el cálculo: "31 presupuestos sin seguimiento × 25% × $180k = $1.395.000".
- Promesa de mandar el primer PDF profesional en 30 minutos.
- Mercado Pago integrado — no le pide cuenta nueva.

**Habit:**
- WhatsApp es lo que ya usa todo el día. Cambiar a una app nueva genera fricción.
- Su sobrino/hija/empleado ya entiende cómo está armado el sistema actual.
- "Si funcionó hasta ahora, ¿para qué cambiar?"

**Anxiety:**
- Miedo a perder semanas configurando algo que después no usa (experiencias previas con Excel y apps que abandonó).
- Miedo a parecer pretencioso ante clientes acostumbrados al trato informal.
- Miedo a comprometerse con un gasto fijo más en un mes complicado.
- Miedo a que el equipo no lo adopte y quede peor que antes.

**Implicación para messaging:** subir el Push (concretar el costo invisible: "$1.4M perdidos al año"), reforzar el Pull con metáforas tangibles (Kangoo), y desactivar Anxiety con prueba sin riesgo (plan Free + garantía 30 minutos + cancelás en un clic).

---

## Customer Language

**How they describe the problem:**
- *"A fin de mes laburé como un animal y no sé adónde fue la plata."*
- *"Tengo que organizarme mejor."* (frase recurrente, todas las semanas, sin acción)
- *"Me lo escribí en una hojita y se me perdió."*
- *"Le mandé el presupuesto por WhatsApp y nunca más supe nada."*
- *"Held together with text messages, sticky notes, and memory."* (research internacional)
- *"Me dio vergüenza de mí misma."* (Sandra, mandando algo en Word de 10 minutos)
- *"El sistema en el que laburamos está diseñado para olvidarse. No nosotros. El sistema."*
- *"Contraté gente para tener más tiempo. Terminé perdiendo más tiempo controlándolos."*
- *"Me independicé para ser mi propia jefa. Hoy soy la peor jefa que tuve."*

**How they describe us (post-uso):**
- *"El sistema se acuerda de lo que yo siempre me olvido."*
- *"No conseguí más clientes. Conseguí la plata que ya era mía y se me escapaba."*
- *"El negocio trabajó mientras yo dormía."* (Nicolás, sobre reservas con seña)
- *"Mandé el primer PDF en 20 minutos. El cliente me dijo 'qué bien presentado'."* (Sandra)

**Words to use:**
- "Plata" (no "dinero", no "ingresos")
- "Laburar", "estar a full", "no parar"
- "Presupuesto", "trabajo", "cliente" (no "estimate", "job", "lead")
- "Cobrar", "facturar", "pasar el cobro"
- "Pendientes de cobro", "lo que ya laburé"
- "Tu negocio", "lo tuyo"
- "Te avisa", "se encarga", "no se te escapa"
- "En 5 minutos", "sin vueltas", "directo"
- "Hecho en Rosario / hecho acá / hecho para vos"
- "La Kangoo", "la camioneta", "el celular"

**Words to avoid:**
- "Optimizar", "potenciar", "escalar", "transformar tu negocio" (jerga de SaaS)
- "Plataforma integral", "solución end-to-end", "ecosistema"
- "Empresario", "emprendedor visionario" (los aleja: ellos se sienten "tipos que laburan")
- "Workflow", "pipeline", "funnel" (en inglés)
- "Por solo X dólares" / cualquier referencia a USD
- "Gratis para siempre" (genera desconfianza en este perfil)
- "Revolucionario", "disruptivo", "innovador"
- "Crecé 10x", "factura más" (suena a curso de coaching)

**Glossary:**

| Término | Significado en Ofikio |
|---------|----------------------|
| Trabajo | Cada servicio que hace el técnico (instalación, reparación, sesión, etc.). Tiene estados: Pendiente → En curso → Completado → Cobrado / Cancelado. |
| Presupuesto | El precio que el técnico le manda al cliente *antes* de hacer el trabajo. Estados: Borrador → Enviado → Aceptado / Rechazado. |
| Cliente | Persona o empresa con ficha (nombre, teléfono, dirección, historial). |
| Recontacto | Sugerencia automática de retomar contacto con un cliente que no tiene actividad reciente. |
| Perfil público | Página `/p/[slug]` que el técnico comparte para que el cliente vea su oficio, zona y reseñas. |
| Seña | Pago parcial al reservar un turno, vía Mercado Pago. |
| Plan Equipo | Suscripción multi-técnico (2-5) con asignación de trabajos y reportes por persona. |
| Recontacto automático | Detección de clientes inactivos + sugerencia de mensaje de WhatsApp prearmado. |

---

## Brand Voice

**Tone:** Cómplice y respetuoso. Le hablamos al técnico como un par, no como un coach ni como un vendedor. No nos hacemos los que sabemos más de su oficio — sabemos del nuestro (software) y reconocemos que él sabe del suyo. Honesto sobre lo que la app hace y lo que no. Sin urgencia falsa, sin "últimas plazas", sin contadores de descuento.

**Style:**
- **Argentino rioplatense neutro.** Voseo natural ("vos podés", "te avisa"). Sin "tú" ni "ustedes" peninsular. Sin lunfardo cerrado de un solo barrio.
- **Frases cortas.** Si una idea no entra en una pantalla de celular, sobra texto.
- **Concreto sobre abstracto.** "Recuperás 3 horas a la semana" mejor que "más tiempo libre". "Mandás un PDF en 5 minutos" mejor que "agilizás presupuestos".
- **Metáforas físicas, no abstractas.** La Kangoo, las herramientas, la libreta, el WhatsApp. No "el ecosistema digital".
- **Antes / después** como estructura preferida.
- **Datos específicos** (cantidad de presupuestos, ticket promedio, % de cierre) en vez de "más / mejor / mucho".

**Personality:**
- **El amigo que entiende cómo trabajás.** No el consultor de empresa grande.
- **Cómplice del técnico contra los sistemas mal diseñados.** "El problema no sos vos. Es el sistema."
- **Argentino orgulloso pero sin chauvinismo.** Hecho en Rosario, no como bandera, como hecho práctico (precios en pesos, integración con Mercado Pago, IA con datos locales).
- **Honesto sobre las limitaciones.** No reemplaza el facturador AFIP. No es para empresas de 20 técnicos. Decirlo abre confianza.

**Big Idea (mensaje raíz):** *Tu negocio no tiene problema de trabajo. Tiene problema de sistema.*

**Versión punzante:** *No perdés clientes porque cobrás caro. Los perdés porque tu sistema de presupuestos es una conversación de WhatsApp.*

---

## Proof Points

**Metrics (estimaciones del research, validar con cohort interna):**
- Reducción de tiempo de admin: de 1-3 hs/noche a < 30 min/día.
- Mejora de tasa de cierre de presupuestos: +25% al activar seguimiento automático (estimado vs baseline WhatsApp).
- Time-to-value: primer presupuesto profesional enviado en < 30 minutos desde el alta.

**Customers (estado actual: validar y completar con casos reales):**
- *(pendiente de poblar con primeros casos reales: nombre, oficio, ciudad, métrica de impacto)*
- Casos prototípicos del research: Ariel (plomero, Rosario, 41), Hernán (electricista, Rosario, 38), Sandra (limpieza, GBA, 44).

**Testimonials (verbatim del research — usar como modelo, reemplazar con casos reales cuando estén):**
> *"No conseguí más clientes. Conseguí la plata que ya era mía y se me escapaba."* — Ariel, plomero matriculado, Rosario
> *"El sistema se acuerda de lo que yo siempre me olvido."* — Ariel, plomero
> *"El negocio trabajó mientras yo dormía."* — Nicolás, fotógrafo, CABA

**Value themes:**

| Theme | Proof |
|-------|-------|
| Recuperás plata que ya era tuya | Cálculo del research: 31 presupuestos sin seguimiento × 25% × $180k = $1.395.000 al año |
| Te ven como empresa, no como particular | PDF profesional con logo + perfil público + reseñas |
| Trabaja mientras vos trabajás | Recontacto automático, recordatorios, reservas con seña 24/7 |
| Hecho en Argentina para Argentina | Pesos, Mercado Pago, IA con precios locales, soporte humano por WhatsApp |
| Sin compromiso, sin riesgo | Free plan, 30 min para primer presupuesto, cancelás en un clic |
| Empezás en 5 minutos, no en 5 semanas | Sin onboarding pago, sin llamada de venta, sin contrato |

**Garantías:**
- **Primer presupuesto en 30 minutos** o te devolvemos la plata.
- **Sin contrato** — cancelás cuando quieras, en un clic.
- **Precio fijo** — el precio que ves es el que pagás. Sin módulos ocultos.
- **Soporte humano** — respuesta por WhatsApp en menos de 24 hs.

---

## Goals

**Business goal:** Dominar la categoría de FSM en Argentina antes de que llegue Jobber/HCP localizado. Construir el default mental de "software para técnicos argentinos = Ofikio" en los próximos 18 meses.

**Conversion action (north star):**
1. **Sign-up al plan Free** desde landing pública.
2. **Activación:** mandar el primer presupuesto profesional dentro de las primeras 24 horas.
3. **Conversión a Pro:** upgrade dentro de los primeros 30 días.

**Funnel objetivo (referencia):**
- Visita landing → Sign-up Free: meta a fijar tras baseline
- Sign-up Free → Primer presupuesto enviado (activación): meta a fijar
- Activación → Upgrade a Pro a 30 días: meta a fijar
- Pro mes 1 → Pro mes 6 (retención): meta a fijar

**Current metrics:** *(pendiente de poblar con datos reales de GA4 + Stripe/Mercado Pago una vez integrados los MCPs en Fase 1)*

**Niveles de conciencia del mercado:**
- 70% Problem-Aware → necesita educación: "el problema no sos vos, es el sistema"
- 20% Solution-Aware (vio Jobber y rebotó) → necesita comparación: "Ofikio vs Jobber, en pesos"
- 10% Product-Aware → necesita prueba: demo, garantía 30 min

**Sofisticación de mercado:** Stage 1-2 en Argentina. Promesas directas y fuertes todavía funcionan ("Recuperás $1.4M al año en presupuestos olvidados"). Stage 3-4 globalmente — para mensajes a expat audiences hay que sofisticar el ángulo.

---

## Notes para los agentes que lean este archivo

1. **Antes de cualquier output de marketing**, releer este archivo y anclar todo en el ICP correcto (Hernán por defecto si no se especifica).
2. **Idioma:** español rioplatense argentino. Voseo natural. Ver "Words to use / Words to avoid".
3. **Verbatim:** las frases entre comillas en este doc son oro para copy. Reusarlas literal cuando aplique.
4. **Avatar primario para campañas top-of-funnel:** Hernán. Para casos específicos (limpieza, fotógrafos, equipos), bajar al persona correspondiente.
5. **Big Idea raíz:** *"Tu negocio no tiene problema de trabajo. Tiene problema de sistema."* Todo mensaje top-of-funnel debe poder rastrearse a esta idea.
6. **Pricing siempre en pesos.** Nunca mencionar USD salvo en comparativas explícitas con competidores extranjeros.
7. **Lo que NO somos:** facturador AFIP, ERP, CRM enterprise, software para empresas de 20+ técnicos. Decirlo abre confianza.

---

*Para actualizar este documento, ejecutar `/product-marketing-context` o pedirle al agente "actualicemos el product marketing context".*
