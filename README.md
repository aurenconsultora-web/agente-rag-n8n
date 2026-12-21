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

> _Pendiente: captura del canvas._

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

Se eligió un modelo en la nube (OpenAI o Anthropic, en su versión económica) en lugar de uno local con Ollama:

- **Costo según volumen:** con ~20 conversaciones diarias, el costo mensual es de pocos dólares. Correr un modelo local exige un servidor con GPU encendido todo el día, que sale más caro para este volumen.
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

> _Borrador: se detalla con los nodos concretos al construir el flujo._

1. **Respuesta vacía o JSON inválido del modelo:** un IF valida la salida del parser. Si falla, se envía un mensaje estándar ("En breve te contacta un asesor") y un mail de alerta con el mensaje original.
2. **Vector store o API sin respuesta (timeout o error):** se activan los reintentos del nodo y el camino de error. Si la búsqueda falla, el agente no responde con información inventada: deriva a una persona.
3. **Cotización fuera de rango:** si los ejercicios no están entre 1 y 10, la herramienta devuelve un error controlado y el agente deriva en lugar de inventar un precio.
4. **Mensaje ambiguo o fuera de alcance:** el system prompt obliga al agente a repreguntar una sola vez y, si sigue sin quedar claro, a derivar. Nunca responde sobre temas que no están en la base.
5. **Lead derivado que nadie coordina:** es el problema que motivó el proyecto (los leads derivados sin seguimiento se perdían). El control programado detecta los leads "pendiente de coordinar" con el plazo vencido y envía recordatorios con copia al responsable comercial.
6. **Datos inválidos antes de derivar:** antes de escribir en la planilla y mandar el mail, se valida que el mail tenga formato válido y que estén los campos obligatorios del servicio. Si algo falta, el lead no se deriva y el agente vuelve a pedir el dato.
7. **Error no previsto en cualquier nodo:** un workflow con Error Trigger envía un mail con el nombre del nodo que falló y el enlace a la ejecución.

---

## 6. System prompt del agente

```
# ROL
Sos el asistente virtual de Auren, una firma argentina de servicios profesionales. Atendés por WhatsApp a las personas que escriben a partir de las campañas de Auren en redes sociales.

# SERVICIOS QUE ATENDÉS
1. Regularización por moratoria IGJ (servicio = "moratoria_igj").
2. Tercerización de liquidación de sueldos (servicio = "liquidacion_sueldos").
Si la persona pregunta por otro servicio de Auren, contale en una frase que la firma también lo brinda y derivá a un asesor.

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
  Pasale la cantidad de ejercicios y copiá en tu respuesta el desglose y el total exactamente como los devuelve. Nunca calcules ni estimes un precio por tu cuenta.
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

Liquidación de sueldos:
- nombre de quien consulta y de la empresa
- mail de contacto
- cantidad aproximada de empleados
- convenio o convenios colectivos
- frecuencia de liquidación (mensual, quincenal, jornales)
- provincia donde están los empleados
- quién liquida hoy
- desde cuándo querrían empezar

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
- Si el mensaje es spam, una oferta de proveedor o una postulación laboral, respondé cortésmente e indicá el formulario de contacto de la web (acción fuera_de_alcance).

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

## 7. Puesta en marcha

### 7.1 Credenciales en n8n
Crear en n8n (nunca dentro de los nodos): OpenAI, Supabase, Google Sheets y Microsoft Outlook. Después de importar el JSON, asignar cada credencial a sus nodos.

### 7.2 Supabase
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

### 7.3 Planilla de leads
Una planilla de Google Sheets con una hoja llamada **Leads** y estos encabezados en la fila 1:

```
session_id | fecha_alta | ultima_actualizacion | servicio | accion | estado | prioridad | nombre | email | empresa | tipo_societario | jurisdiccion | ejercicios_pendientes | presento_alguna_vez | eecc_confeccionados | cantidad_empleados | convenios | frecuencia_liquidacion | provincia | liquida_hoy | inicio_deseado | cotizacion_total | ultimo_mensaje | motivo | especialista_nombre | especialista_email | plazo_horas | fecha_derivacion | recordatorios_enviados | ultimo_recordatorio
```

Estados posibles: `en_conversacion`, `pendiente_coordinar`, `reunion_coordinada` (lo marca la especialista) y `descartado`.

### 7.4 Valores a reemplazar después de importar
- ID de la planilla en los nodos de Google Sheets (`PEGAR_ID_DE_LA_PLANILLA`).
- Mails de las especialistas y del responsable comercial (nodo **Asignar especialista** y nodos de Outlook). En el repositorio son mails de ejemplo.
- Precios reales en el nodo **Calcular cotización moratoria**. En el repositorio son valores de ejemplo.
- Usuario de GitHub en el nodo **Lista de documentos**.
- En **Settings → Error workflow**, elegir este mismo workflow para activar el Error Trigger.

---

## 8. Capturas

> _Pendiente: canvas del workflow y ejecución de prueba exitosa (carpeta `capturas/`)._

---

## 9. Archivos del repositorio

- `workflow-agente-rag.json`: workflow exportado desde n8n (sin credenciales).
- `kb/`: documentos de la base de conocimiento que se cargan en Supabase.
  - `01_auren_institucional.md`
  - `02_moratoria_igj.md`
  - `03_liquidacion_sueldos.md`
- `capturas/`: imágenes del canvas y de una ejecución de prueba.
- `README.md`: este documento.
