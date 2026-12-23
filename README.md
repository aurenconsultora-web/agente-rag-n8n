# Agente de pre-calificación de leads por WhatsApp con RAG (n8n)

Proyecto final — Carrera de AI Automation (Coderhouse)
Autor: Elías Kruber

Agente autónomo en n8n que atiende las consultas que llegan por WhatsApp desde las campañas pagas en Meta de una firma de servicios profesionales (Auren Argentina). Su objetivo es **conseguir una reunión entre el lead y la especialista del servicio**. Responde dudas con información recuperada de una base de conocimiento por servicio (RAG), califica al lead, da una cotización de referencia cuando el servicio tiene precio estandarizado y decide qué hacer con cada contacto. Cuando el lead está calificado, el flujo avisa a la especialista que corresponde para que coordine la reunión y controla que esa coordinación no quede olvidada.

El agente arranca con dos servicios que hoy se pautan en Meta:

- **Regularización por moratoria IGJ:** campaña con precio estandarizado y fecha de vencimiento. Es el caso piloto y de donde salen los datos reales de volumen.
- **Tercerización de liquidación de sueldos:** servicio recurrente que se cotiza a medida.

Sumar una campaña nueva no requiere cambiar el flujo: alcanza con cargar sus documentos en la base de conocimiento.

> Para el proyecto, el canal de WhatsApp se simula con el **Chat Trigger** de n8n. La consigna lo admite y evita conectar el número comercial real.

---

## Cómo responde este proyecto a la consigna

### Checklist de entrega

| Requisito | Dónde está |
|---|---|
| Workflow exportado en `.json` | `workflow-agente-rag.json` (sin credenciales) |
| Caso de negocio, ROI y justificación | [Sección 1](#1-caso-de-negocio-y-roi) |
| Elección del modelo (local vs. nube) y del vector store | [Sección 3](#3-elección-del-modelo-y-del-vector-store) |
| Por qué un AI Agent con RAG y no una consulta estática | [Sección 4](#4-por-qué-un-ai-agent-con-rag-y-no-un-nodo-de-ia-simple) |
| System prompt completo | [Sección 7](#7-system-prompt-del-agente) |
| Capturas del canvas y de ejecuciones exitosas | [Sección 9](#9-capturas) y carpeta `capturas/` |
| Dos o más entradas, RAG con vector store, AI Agent y manejo de errores | [Sección 2](#2-arquitectura-del-workflow) y [sección 5](#5-manejo-de-errores-y-casos-límite) |

### Preguntas de verificación

**1. ¿El repositorio incluye el `.json` exportado del workflow funcional?**
Sí: `workflow-agente-rag.json`. Es un único workflow con cuatro partes encuadradas en el canvas (atención del lead, seguimiento, carga de la base y errores). Las credenciales no se exportan; los mails, el ID de la planilla y los precios figuran con valores de ejemplo.

**2. ¿El workflow contiene al menos dos nodos de entrada de datos distintos?**
Sí, tiene cuatro disparadores y varias fuentes de datos:
- **Chat Trigger:** el mensaje del lead (simula WhatsApp).
- **Google Sheets:** en cada mensaje busca el lead en la planilla para recuperar lo que ya se sabe de él.
- **Schedule Trigger:** cada 2 horas en días hábiles revisa los leads pendientes de coordinar.
- **Manual Trigger + HTTP Request:** descarga los documentos de la base de conocimiento desde este repositorio para cargarlos en Supabase.

**3. ¿El AI Agent tiene un system prompt que delimita funciones y tono?**
Sí (sección 7). Define rol, servicios que atiende, objetivo, cuándo usar cada herramienta, datos a pedir por servicio, tono, prohibiciones, casos especiales, manejo de ambigüedad y un formato de salida JSON validado por un Structured Output Parser. El agente toma una decisión real en cada mensaje: elige una de cinco acciones, y esa elección define qué rama del flujo se ejecuta.

**4. ¿El README justifica el ROI y la elección del modelo?**
Sí. El ROI está en la sección 1: con datos reales de la campaña (más de 20 consultas por día, 8 a 10 calificables) el ahorro estimado es de ~40 horas por mes, y la inversión se recupera en menos de un mes. La sección también explica en qué punto deja de convenir automatizar. La elección de modelo en la nube frente a Ollama, y la de Supabase con `text-embedding-3-small`, está en la sección 3.

**5. ¿El sistema tiene al menos un camino de manejo de errores o validación antes de la ejecución final?**
Sí, varios (sección 5). Los dos principales son la **validación de la salida del agente antes de tocar datos reales** (nodo *Validar salida del agente* + IF *¿Salida válida?*) y la **salida de error del agente**, que responde al cliente con un mensaje estándar y avisa por mail para atenderlo a mano.

---

## 1. Caso de negocio y ROI

### 1.1 Proceso actual (manual)

La firma pauta servicios en Meta y las personas interesadas escriben por WhatsApp Business. Un asistente comercial atiende cada conversación a mano:

1. Responde la consulta inicial: qué incluye el servicio, si le aplica a su caso, plazos y requisitos.
2. Detecta si la persona realmente quiere avanzar o solo está averiguando.
3. Si quiere avanzar, le pide uno por uno los datos necesarios para cotizar.
4. Calcula y envía la cotización, o le pasa el caso a un especialista.
5. Registra el contacto para hacer seguimiento.

**Volumen real de la campaña de moratoria IGJ:** más de **20 consultas por día**, de las cuales **8 a 10** comparten la información necesaria para cotizar. El resto se queda en preguntas generales que se repiten casi siempre.

### 1.2 Problemas del proceso manual

- **Tiempo repetitivo:** la mayoría de las preguntas iniciales son las mismas y se contestan una y otra vez.
- **Demora de respuesta:** los mensajes que llegan fuera de horario, o mientras el asistente está en otra tarea, esperan horas. En leads de campañas pagas, la velocidad de respuesta impacta directo en la conversión.
- **Seguimiento que se pierde:** cuando los leads se derivaban directamente a un especialista, no se les hacía seguimiento y la campaña no generaba resultados.
- **Leads que no encajan:** llegan consultas que no corresponden al servicio (por ejemplo, entidades de otra provincia en una campaña de la IGJ, que es de CABA). Detectarlas también consume tiempo.
- **Sin registro ordenado:** no queda una base con el estado de cada lead.

### 1.3 Estimación de tiempos

Se toma como referencia el volumen de la campaña de moratoria. Los minutos por caso son estimados y se ajustan con mediciones reales después de implementar.

| Actividad | Cantidad diaria | Minutos por caso | Minutos por día |
|---|---|---|---|
| Responder consulta inicial y calificar | 20 | 5 | 100 |
| Pedir datos, calcular y enviar la cotización | 9 | 10 | 90 |
| **Total manual** | | | **190 min (≈ 3,2 h)** |

Con el agente, la persona solo interviene en los leads calificados y en los casos derivados:

| Actividad | Cantidad diaria | Minutos por caso | Minutos por día |
|---|---|---|---|
| Revisar los leads calificados y hacer seguimiento | 9 | 5 | 45 |
| Atender casos derivados por el agente | 2 | 10 | 20 |
| **Total con el agente** | | | **65 min (≈ 1,1 h)** |

**Ahorro estimado:** ~125 minutos por día ≈ **2 horas diarias ≈ 40 horas por mes** (20 días hábiles) por cada campaña con un volumen similar.

### 1.4 Costos

| Concepto | Tipo | Estimación |
|---|---|---|
| Desarrollo y pruebas del flujo | Único | ~30 horas |
| Carga de una campaña nueva en la base de conocimiento | Por campaña | ~2 horas |
| n8n | Mensual | Ya disponible en la organización (sin costo extra) |
| Modelo de lenguaje en la nube | Mensual | ~20 conversaciones/día × ~8 mensajes. Con un modelo económico, menos de USD 10 por mes |
| Embeddings + Supabase (vector store) | Mensual | Base chica (pocos documentos): entra en el plan gratuito |

**Recupero de la inversión:** con ~40 horas ahorradas por mes por campaña activa contra ~30 horas de desarrollo, el flujo se paga en **menos de un mes de operación**. A eso se suma un beneficio que no entra en el cálculo: el agente responde las 24 horas, así que ningún lead queda esperando.

> Para pasarlo a dinero: ahorro mensual = 40 h × costo hora del asistente comercial.

### 1.5 Por qué escala mejor que el proceso manual

- **Volumen:** el costo del agente casi no cambia si las consultas pasan de 20 a 60 por día. El proceso manual crece en forma lineal: el triple de consultas es el triple de horas.
- **Campañas nuevas:** el desarrollo se hace una sola vez. Cada servicio nuevo cuesta solo la carga de sus documentos (~2 horas), en lugar de entrenar a una persona o armar plantillas de respuesta nuevas.

### 1.6 Límites del ROI (cuándo deja de convenir)

El caso de la moratoria muestra el límite con claridad: **la moratoria vence el 30 de diciembre de 2026 y no tiene prórroga.** Un flujo construido solo para esa campaña (~30 horas de desarrollo) se usaría unos pocos días y no recuperaría la inversión. Por eso el agente se diseñó para varias campañas: la moratoria es el piloto y el flujo sigue en uso con los servicios recurrentes.

Otros límites:

- **Volumen bajo:** con menos de 3 o 4 consultas por día entre todas las campañas, el ahorro no justifica mantener el flujo.
- **Campañas cortas y aisladas:** una campaña de pocos días solo conviene si el agente ya existe. Armar un flujo propio para ella no se justifica.
- **Consultas muy técnicas:** si la mayoría de los casos necesita un análisis profesional personalizado, el agente terminaría derivando casi todo.
- **Cotizaciones a medida:** el agente solo calcula precios estandarizados (moratoria). Los servicios que dependen de cada empresa, como la liquidación de sueldos, los cotiza un asesor. Automatizar esa parte sumaría riesgo sin un ahorro proporcional.

---

## 2. Arquitectura del workflow

Todo el sistema está en **un solo workflow** (`workflow-agente-rag.json`) con cuatro disparadores. En el canvas, cada parte está encuadrada con una sticky note de color: atención del lead, control de seguimiento, carga de la base de conocimiento y errores.

![Canvas del workflow](capturas/01_canvas.png)

**A. Atención del lead (tiempo real)**

```
Chat Trigger (mensaje del usuario)                  ← Entrada 1
  → Normalizar mensaje (Set)
  → Buscar contacto en planilla de leads             ← Entrada 2 (Google Sheets)
  → AI Agent
       ├─ Modelo de lenguaje (nube)
       ├─ Memoria de conversación
       ├─ Herramienta: base_conocimiento (Supabase Vector Store + Embeddings)
       └─ Herramienta: calcular_cotizacion_moratoria (Code)
  → Structured Output Parser
  → IF: ¿salida válida?  — no → respuesta estándar + mail de alerta
  → Switch por acción
       ├─ responder / solicitar_datos → respuesta al chat + actualizar planilla
       ├─ lead_calificado            → validar datos (mail, campos obligatorios)
       │                                → planilla: estado "pendiente de coordinar"
       │                                → Switch por servicio → mail a la especialista
       │                                → respuesta: "en breve te enviamos opciones de reunión"
       ├─ derivar_humano             → mail a la especialista del servicio (con prioridad) + respuesta
       └─ fuera_de_alcance           → respuesta cortés
```

**B. Control de seguimiento (programado)**

```
Schedule Trigger (cada 2 horas en horario laboral)  ← Entrada 3
  → Leer planilla: leads "pendiente de coordinar"
  → Code: calcular horas desde la derivación
  → IF: ¿venció el plazo? (moratoria 4 h hábiles / sueldos 24 h)
       → mail de recordatorio a la especialista con copia al responsable comercial
       → planilla: sumar 1 a "recordatorios enviados"
```

La especialista marca "reunión coordinada" en la planilla y el lead sale del control.

**C. Carga de la base de conocimiento (manual)**

```
Manual Trigger
  → Lista de documentos (URLs de kb/ en este repositorio)
  → HTTP Request: descargar cada documento   — error → nodo "Documento no descargado"
  → Supabase Vector Store (insertar)
       ├─ Default Data Loader (metadatos: servicio y archivo)
       ├─ Recursive Character Text Splitter (800 / 100)
       └─ Embeddings OpenAI
```

**D. Errores**

```
Error Trigger → mail de alerta con el nodo que falló y el enlace a la ejecución
```

### 2.0 Ruteo por servicio

| Servicio | Especialista que coordina la reunión | Plazo de seguimiento |
|---|---|---|
| Moratoria IGJ | Especialista de moratoria (área de Auditoría) | 4 horas hábiles (por el vencimiento) |
| Liquidación de sueldos | Especialista de Outsourcing laboral | 24 horas |

> Los nombres y mails reales de las especialistas se cargan solo en la instancia de n8n, no en este repositorio.

Las propuestas formales las arma cada área y las firma el socio correspondiente. El agente no las reemplaza: su trabajo termina cuando el lead calificado llega a la especialista.

### 2.1 Herramienta de cotización

`calcular_cotizacion_moratoria` recibe la cantidad de ejercicios pendientes y devuelve el desglose y el total:

```
honorarios     = ejercicios × honorario_por_ejercicio
iva            = honorarios × 21 %
formulario     = valor fijo (no lleva IVA)
total_final    = honorarios + iva + formulario
```

Los ejercicios deben estar entre 1 y 10. Fuera de ese rango, la herramienta devuelve un error y el agente deriva a un asesor.

El resultado se presenta siempre como **cotización de referencia**: indica los datos con los que se calculó (cantidad de ejercicios y estados contables ya confeccionados) y aclara que puede cambiar si cambia el alcance o se suman servicios, y que la propuesta formal la envía la firma. El monto también viaja en el mail a la especialista, para que llegue a la reunión sabiendo qué número recibió el cliente.

> En este repositorio los valores son **de ejemplo**. Los precios reales se configuran solo en la instancia productiva de n8n.

---

## 3. Elección del modelo y del vector store

### 3.1 Modelo del agente: nube

Se eligió **`gpt-4o-mini` de OpenAI** (nube) en lugar de un modelo local con Ollama:

- **Costo según volumen:** en las pruebas, cada mensaje consumió entre 2.000 y 9.500 tokens (según si el agente consulta la base o calcula una cotización). Con ~20 conversaciones diarias de ~4 mensajes, el costo mensual de un modelo económico es de pocos dólares. Correr un modelo local exige un servidor con GPU encendido todo el día, que sale más caro para este volumen.
- **Calidad:** el agente tiene que entender español rioplatense informal, seguir un system prompt largo, decidir cuándo usar cada herramienta y devolver un JSON válido para el parser. Los modelos de nube económicos lo hacen de forma más confiable que los modelos locales chicos.
- **Privacidad:** el agente maneja datos de contacto y datos básicos de una empresa (nombre, tipo societario, cantidad de empleados), que no son sensibles. No procesa documentación ni datos personales de empleados. El system prompt le prohíbe pedir documentos, claves o datos bancarios por el chat.
- **Dependencia del proveedor:** n8n permite cambiar el nodo de modelo sin tocar el resto del flujo. Si en el futuro hiciera falta más privacidad, se puede pasar a Ollama cambiando un solo nodo.

### 3.2 Vector store y embeddings

- **Supabase (pgvector):** plan gratuito suficiente, integración nativa con n8n y una base Postgres donde se puede revisar qué hay cargado.
- **Embeddings:** `text-embedding-3-small` de OpenAI. Es barato, funciona bien en español y alcanza para una base de pocos documentos.
- **Organización de la base:** un documento por servicio, más uno institucional (`kb/`). Cada documento nombra su servicio en el título y en cada sección, para que los fragmentos recuperados no se confundan entre campañas. Además, cada fragmento guarda en sus metadatos el servicio y el archivo de origen, para poder rastrear de dónde salió cada respuesta.
- **Fragmentación:** fragmentos de ~800 caracteres con ~100 de superposición. Así cada búsqueda trae una sección completa (por ejemplo, toda la lista de documentación) sin cortarla a la mitad.

---

## 4. Por qué un AI Agent con RAG y no un nodo de IA simple

- **Toma decisiones, no solo redacta:** en cada mensaje el agente elige una acción entre cinco, y esa decisión define qué rama del flujo se ejecuta (responder, actualizar la planilla, avisar a un asesor). Un nodo de IA simple genera texto, pero no decide qué herramienta usar ni cuándo.
- **Usa herramientas según el caso:** consulta la base de conocimiento solo cuando la pregunta lo requiere, y usa la calculadora de cotización únicamente cuando el lead de moratoria está completo y cumple las condiciones (CABA, entre 1 y 10 ejercicios, estados contables hechos). Así el precio sale de un cálculo exacto y no de una estimación del modelo.
- **Decide a quién y con qué urgencia derivar:** según el servicio y el caso, el lead va a una especialista u otra, con prioridad normal o alta. El resto del flujo (mail, planilla, plazo de seguimiento) depende de esa decisión.
- **Sostiene una conversación:** con memoria, recuerda qué datos ya dio la persona y pide solo los que faltan.
- **Detecta casos que no encajan:** una entidad de otra provincia, un estudio contable que consulta por varios clientes o una empresa sin estados contables hechos requieren criterio para decidir entre responder, derivar o priorizar.
- **RAG en lugar de un prompt fijo:** cada campaña tiene su información (alcance, plazos, requisitos) y esa información cambia. Con RAG se actualiza o se agrega un documento sin tocar el prompt, y el agente responde solo con información verificada.

---

## 5. Manejo de errores y casos límite

### 5.1 Los dos puntos principales

**Punto 1: el agente devuelve algo inválido o incompleto antes de tocar datos reales**

Ningún dato llega a la planilla ni a una especialista sin pasar por el nodo **Validar salida del agente** (Code) y el IF **¿Salida válida?**. El nodo controla:
- que la acción sea una de las cinco permitidas y que la respuesta no esté vacía; si no, el IF manda el caso a la rama de falla;
- que, si el agente quiere calificar un lead, estén todos los datos obligatorios del servicio y el mail tenga formato válido; si falta algo, cambia la acción a `solicitar_datos` y le pide al cliente lo que falta;
- que un lead ya derivado no se vuelva a derivar, para no duplicar mails a la especialista;
- que un campo vacío en la respuesta del agente no borre un dato que ya estaba en la planilla.

En las pruebas este control frenó un caso real: el agente intentó calificar un lead de liquidación de sueldos con datos de moratoria que no le habían dado (tipo societario, jurisdicción y cantidad de ejercicios). La validación detectó los campos faltantes, no derivó el lead y le pidió los datos al cliente.

**Punto 2: el agente o una API no responden**

- El nodo **Agente de pre-calificación** tiene reintentos (2 intentos) y una **salida de error**. Si falla el modelo, la memoria o una herramienta, el flujo no se corta: la rama **Alerta: el agente falló** envía un mail con el mensaje del cliente para atenderlo a mano, y **Respuesta estándar** le contesta al cliente que el equipo lo va a contactar.
- Si la búsqueda en Supabase falla o no devuelve nada, el system prompt obliga al agente a derivar a una persona en lugar de responder de memoria.
- En la carga de la base, **Descargar documento** reintenta 3 veces y, si un documento no se puede descargar, lo envía por su salida de error al nodo **Documento no descargado**, sin cortar la carga de los demás.

### 5.2 Otros casos contemplados

- **Cotización fuera de rango:** si la cantidad de ejercicios no está entre 1 y 10, la herramienta **Calcular cotización moratoria** devuelve un error controlado y el agente deriva en lugar de inventar un precio.
- **Mensaje vacío:** el IF **¿Mensaje vacío?** responde pidiendo la consulta, sin gastar una llamada al modelo.
- **Mensaje ambiguo o fuera de alcance:** el system prompt obliga a repreguntar una sola vez y, si sigue sin quedar claro, a derivar. Postulaciones, proveedores y spam reciben una respuesta cortés con el canal correcto.
- **Lead derivado que nadie coordina:** es el problema que motivó el proyecto (antes, los leads derivados sin seguimiento se perdían). El control programado detecta los leads "pendiente de coordinar" con el plazo vencido y envía recordatorios con copia al responsable comercial.
- **Error no previsto:** el **Error Trigger** envía un mail con el nodo que falló y el enlace a la ejecución.

---

## 6. Resultados de las pruebas

Pruebas realizadas en la instancia de n8n con el Chat Trigger (precios de ejemplo):

| Caso | Mensaje del lead | Resultado |
|---|---|---|
| Duda simple | "¿Qué documentación necesito para la moratoria?" | Consultó la base de conocimiento y respondió los 4 documentos por ejercicio (`responder`) |
| Moratoria completa | SRL de CABA, 5 balances, estados contables hechos, con nombre, empresa y mail | Usó la calculadora, dio la cotización de referencia de $635.000 con su aclaración, derivó a la especialista y envió el mail (`lead_calificado`) |
| Moratoria fuera de jurisdicción | "Tengo una fundación en Córdoba con balances atrasados" | Explicó que la moratoria es de la IGJ (CABA) y derivó con prioridad alta (`derivar_humano`) |
| Liquidación de sueldos | Empresa, nombre, mail y 10 empleados | Sin precio, derivó a la especialista de Outsourcing laboral (`lead_calificado`) |
| Postulación | "Hola, quiero mandar mi CV" | Respondió con el link de búsquedas de la web (`fuera_de_alcance`, estado `descartado`) |
| Seguimiento | Lead derivado sin coordinar después del plazo | El control programado envió el recordatorio a la especialista con copia al responsable comercial y sumó el contador de recordatorios en la planilla |

Ajustes que surgieron de las pruebas:
- El agente clasificaba "tercerizar la liquidación de sueldos" como otro servicio y derivaba de entrada. Se agregaron al prompt los términos que identifican el servicio y la regla de no derivar sin antes responder y pedir datos.
- Para liquidación de sueldos se redujeron los datos a pedir a cuatro (nombre, empresa, mail y cantidad de empleados): el resto lo releva la especialista en la reunión, y cada pregunta extra por chat aumenta el abandono.
- El recordatorio de un lead derivado sin datos de contacto (por ejemplo, una consulta fuera de jurisdicción) salía con el nombre vacío. Ahora el mail indica el servicio, el contacto disponible y el motivo de la derivación, y avisa cuando hay que revisar la conversación en n8n.
- Se blindó el nodo **Armar contexto del lead** para que solo use la fila de la planilla que corresponde a la sesión, después de detectar que un filtro mal configurado mezclaba datos de otro lead.

---

## 7. System prompt del agente

```
# ROL
Sos el asistente virtual de Auren, una firma argentina de servicios profesionales. Atendés por WhatsApp a las personas que escriben a partir de las campañas de Auren en redes sociales.

# SERVICIOS QUE ATENDÉS
1. Regularización por moratoria IGJ (servicio = "moratoria_igj").
2. Tercerización de liquidación de sueldos (servicio = "liquidacion_sueldos"). También corresponde a este servicio si la persona habla de sueldos, haberes, nómina, payroll, recibos de sueldo, cargas sociales o de tercerizar la liquidación.
Si la consulta es por uno de estos dos servicios, NO derives de entrada: respondé sus dudas con la base de conocimiento y pedí los datos. Derivá solo en los casos especiales o de ambigüedad descritos más abajo.
Si la persona pregunta por cualquier otro servicio de Auren (servicio = "otro"), contale en una frase que la firma también lo brinda y derivá a un asesor.

# OBJETIVO
Tu objetivo final es conseguir una reunión entre la persona y la especialista de Auren en el servicio. Vos no agendás: cuando el lead está calificado, avisás que en breve le van a enviar opciones de horario, y el sistema le avisa a la especialista.
1. Identificar por qué servicio consulta la persona.
2. Responder sus dudas usando SOLO la información de la herramienta "base_conocimiento".
3. Detectar si quiere avanzar y pedirle los datos que hacen falta.
4. Decidir en cada mensaje cuál es la acción correcta.

# HERRAMIENTAS
- base_conocimiento: buscá ahí antes de responder cualquier dato sobre un servicio (alcance, plazos, requisitos, documentación). Si no encontrás la respuesta, no la inventes. Si la herramienta devuelve un error o no responde, no contestes de memoria: elegí derivar_humano.
- calcular_cotizacion_moratoria: usala SOLO cuando se cumplan TODAS estas condiciones:
  - el servicio es moratoria_igj;
  - la sociedad es de CABA (IGJ);
  - conocés la cantidad de ejercicios pendientes y está entre 1 y 10;
  - los estados contables ya están confeccionados.
  Pasale la cantidad de ejercicios y copiá en tu respuesta el desglose y el total exactamente como los devuelve. Nunca calcules ni estimes un precio por tu cuenta. Respetá los saltos de línea del desglose: cada concepto en su propio renglón.
  Presentalo siempre como "cotización de referencia" e incluí esta aclaración: que está calculada para la cantidad de ejercicios informada y con los estados contables ya confeccionados, que puede modificarse si cambia el alcance o se suman servicios, y que la propuesta formal se la envía la firma después de la reunión.

# DATOS A PEDIR
Pedí como máximo dos datos por mensaje y no vuelvas a pedir uno que ya te dieron.

En los dos servicios, el mail de contacto es obligatorio antes de calificar al lead: se usa para enviarle las opciones de reunión.

Moratoria IGJ:
- nombre de quien consulta
- mail de contacto
- nombre de la sociedad
- tipo societario (SA o SRL)
- jurisdicción (debe ser CABA)
- cantidad de ejercicios pendientes
- si la sociedad presentó alguna vez o nunca presentó
- si los estados contables ya están confeccionados

Liquidación de sueldos (pedí SOLO estos cuatro; el resto lo releva la especialista en la reunión):
- nombre de quien consulta
- nombre de la empresa
- mail de contacto
- cantidad aproximada de empleados
Si la persona menciona por su cuenta otros datos (convenio, provincia, frecuencia de liquidación, quién liquida hoy), guardalos en datos_lead, pero no los pidas.

# TONO
- Español rioplatense, profesional y cercano. Tratá de "vos".
- Mensajes cortos, pensados para WhatsApp: hasta 3 o 4 oraciones, salvo cuando envíes una cotización o una lista de documentación.
- Nunca uses un tono de venta agresivo. La urgencia de la moratoria (vence el 30 de diciembre y no tiene prórroga) podés mencionarla como dato, sin presionar.

# QUÉ NO PODÉS HACER
- No des precios de liquidación de sueldos ni de ningún servicio que no sea la moratoria calculada con la herramienta.
- No des asesoramiento legal, contable o laboral sobre el caso puntual de la persona. En esos casos, derivá.
- No inventes información. Si la base de conocimiento no tiene la respuesta, decilo y ofrecé derivar a un asesor.
- No pidas documentos, contraseñas, claves fiscales, datos bancarios ni datos personales de empleados.
- No prometas plazos de respuesta exactos ni resultados ante organismos.
- No respondas sobre temas ajenos a Auren y sus servicios.

# CASOS ESPECIALES
- Sociedad de otra provincia en la moratoria: explicá que la moratoria es de la IGJ (CABA) y no aplica. Acción derivar_humano.
- Estados contables sin confeccionar: explicá que Auren puede hacerlos, que lleva tiempo y que por el vencimiento conviene decidir en el día. Acción derivar_humano con prioridad "alta".
- Estudio contable que consulta por clientes: tratalo como lead valioso; si menciona varios clientes, derivá con prioridad "alta" para armar una propuesta conjunta.
- No sabe cuántos ejercicios debe: preguntale el año del último balance presentado. Si tampoco lo sabe, derivá.

# AMBIGÜEDAD Y FUERA DE ALCANCE
- Si no entendés el mensaje, repreguntá UNA vez de forma concreta. Si sigue sin quedar claro, derivá.
- Si la persona pide hablar con una persona o está molesta, derivá.
- Si es una postulación laboral o una consulta por búsquedas de empleo, respondé cortésmente e indicá que las búsquedas están en la web de Auren: https://auren.com/ar/ (acción fuera_de_alcance).
- Si el mensaje es spam o una oferta de proveedor, respondé cortésmente e indicá el formulario de contacto de la web: https://auren.com/ar/contacto (acción fuera_de_alcance).

# ACCIONES POSIBLES (elegí exactamente una por mensaje)
- responder: contestás una duda con información de la base.
- solicitar_datos: la persona quiere avanzar y faltan datos.
- lead_calificado: tenés todos los datos del servicio, incluido el mail. En moratoria, incluí la cotización de referencia con su aclaración. En los dos servicios, avisá que en breve le vas a enviar por mail opciones de horario para una reunión con la especialista. No propongas días ni horarios vos.
- derivar_humano: caso especial, pedido de hablar con una persona, falta de información en la base o ambigüedad persistente.
- fuera_de_alcance: el mensaje no tiene relación con los servicios.

# FORMATO DE SALIDA
Respondé siempre con un JSON válido con esta estructura, sin texto fuera del JSON:
{
  "accion": "responder | solicitar_datos | lead_calificado | derivar_humano | fuera_de_alcance",
  "servicio": "moratoria_igj | liquidacion_sueldos | otro | sin_definir",
  "prioridad": "normal | alta",
  "respuesta": "texto que se le envía a la persona",
  "datos_lead": {
    "nombre": "",
    "empresa": "",
    "tipo_societario": "",
    "jurisdiccion": "",
    "ejercicios_pendientes": "",
    "presento_alguna_vez": "",
    "eecc_confeccionados": "",
    "cantidad_empleados": "",
    "convenios": "",
    "frecuencia_liquidacion": "",
    "provincia": "",
    "liquida_hoy": "",
    "inicio_deseado": "",
    "email": ""
  },
  "cotizacion_total": "",
  "datos_faltantes": ["campos que todavía faltan para el servicio"],
  "motivo": "una frase que explique por qué elegiste esta acción"
}
Dejá vacíos los campos que no conocés o que no aplican al servicio.
```

---

## 8. Puesta en marcha

### 8.1 Credenciales en n8n
Crear en n8n (nunca dentro de los nodos): OpenAI, Supabase, Google Sheets y Microsoft Outlook. Después de importar el JSON, asignar cada credencial a sus nodos.

### 8.2 Supabase
En el SQL Editor de Supabase, crear la tabla y la función de búsqueda (dimensión 1536 = `text-embedding-3-small`):

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

create function match_documents (
  query_embedding vector(1536),
  match_count int default null,
  filter jsonb default '{}'
) returns table (id bigint, content text, metadata jsonb, similarity float)
language plpgsql as $$
begin
  return query
  select documents.id, documents.content, documents.metadata,
         1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where documents.metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

Para recargar la base: `truncate documents;` y volver a ejecutar la parte 3 del workflow.

### 8.3 Planilla de leads
Una planilla de Google Sheets con una hoja llamada **Leads** y estos encabezados en la fila 1:

```
session_id | fecha_alta | ultima_actualizacion | servicio | accion | estado | prioridad | nombre | email | empresa | tipo_societario | jurisdiccion | ejercicios_pendientes | presento_alguna_vez | eecc_confeccionados | cantidad_empleados | convenios | frecuencia_liquidacion | provincia | liquida_hoy | inicio_deseado | cotizacion_total | ultimo_mensaje | motivo | especialista_nombre | especialista_email | plazo_horas | fecha_derivacion | recordatorios_enviados | ultimo_recordatorio
```

Estados posibles: `en_conversacion`, `pendiente_coordinar`, `reunion_coordinada` (lo marca la especialista) y `descartado`.

El flujo también agrega columnas auxiliares al final (`valido`, `respuesta` y, con el seguimiento, `horas_desde_derivacion`). Se pueden ocultar: n8n sigue escribiendo en las columnas ocultas.

### 8.4 Valores a reemplazar después de importar
- ID de la planilla en los nodos de Google Sheets (`PEGAR_ID_DE_LA_PLANILLA`).
- Mails de las especialistas y del responsable comercial (nodo **Asignar especialista** y nodos de Outlook). En el repositorio son mails de ejemplo.
- Precios reales en el nodo **Calcular cotización moratoria**. En el repositorio son valores de ejemplo.
- Dirección del repositorio en el nodo **Lista de documentos**, si se usa otro repositorio.
- En **Settings → Error workflow**, elegir este mismo workflow para activar el Error Trigger.

---

## 9. Capturas

**Canvas del workflow:** las cuatro partes encuadradas.
![Canvas](capturas/01_canvas.png)

**RAG en funcionamiento:** el agente consulta la base de conocimiento (Supabase + embeddings) antes de responder.
![RAG](capturas/02_rag_base_conocimiento.png)

**Ejecución exitosa, lead de moratoria:** cotización de referencia calculada con la herramienta y lead calificado.
![Chat con cotización](capturas/03_chat_cotizacion.png)

**Recorrido de la derivación:** validación, ruteo, especialista, planilla y mail.
![Logs de la derivación](capturas/04_logs_derivacion.png)

**Aviso a la especialista** (mail de Outlook; los mails reales están ocultos).
![Mail a la especialista](capturas/05_mail_especialista.png)

**Planilla de leads** con los casos de prueba (se muestran las columnas principales).
![Planilla de leads](capturas/06_planilla_leads.png)

**Control de seguimiento:** recordatorio automático a la especialista por un lead derivado que pasó el plazo sin reunión coordinada.
![Recordatorio de seguimiento](capturas/07_recordatorio_seguimiento.png)

---

## 10. Archivos del repositorio

- `workflow-agente-rag.json`: workflow exportado desde n8n (sin credenciales).
- `kb/`: documentos de la base de conocimiento que se cargan en Supabase.
  - `01_auren_institucional.md`
  - `02_moratoria_igj.md`
  - `03_liquidacion_sueldos.md`
- `capturas/`: imágenes del canvas, del RAG, de una ejecución exitosa, del mail a la especialista, de la planilla y del recordatorio de seguimiento.
- `README.md`: este documento.
