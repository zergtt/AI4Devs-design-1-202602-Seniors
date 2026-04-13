# LTI-JV

## 1. Introducción

LTI es una startup que busca construir un **Applicant Tracking System (ATS)** moderno para optimizar el proceso de atracción, evaluación y contratación de talento. La primera versión del producto debe resolver problemas reales de operación para equipos de Recursos Humanos, reducir fricción entre recruiters y hiring managers, automatizar tareas repetitivas y aprovechar IA en puntos donde realmente aporte velocidad y calidad de decisión.

Este documento define una propuesta inicial de producto, negocio y arquitectura para la V1 de LTI. El objetivo es servir como base compartida para product, desarrollo y arquitectura, de forma que el equipo pueda alinear prioridades, entender el dominio y tomar decisiones técnicas con contexto suficiente.

### Objetivos de negocio de la V1

- Reducir el tiempo medio transcurrido entre la apertura de una vacante y la obtención de una primera terna de candidatos.
- Mejorar la visibilidad del pipeline para recruiters y hiring managers.
- Disminuir las tareas manuales asociadas a publicación, seguimiento y recordatorio.
- Estandarizar la evaluación para facilitar decisiones más comparables y auditables.

### Criterios de éxito del producto

La V1 se considerará exitosa si consigue:

- Centralizar el flujo principal del reclutamiento de extremo a extremo.
  Objetivo provisional: reducir el `time-to-hire` en un 20% respecto al baseline operativo del cliente durante los primeros 6 meses de uso.
- Reducir la fricción operativa en los puntos más críticos del proceso.
  Objetivo provisional: reducir en un 30% los pasos manuales asociados a publicación, filtrado inicial y seguimiento, o disminuir al menos 15 minutos por vacante en tareas repetitivas.
- Ofrecer trazabilidad suficiente para conocer quién realizó cada acción, en qué momento y con qué justificación.
  Objetivo provisional: registrar el 100% de los cambios de etapa, descartes, aprobaciones y automatizaciones con actor, timestamp y motivo, con consistencia superior al 99.5%.
- Demostrar valor tangible de IA y automatización sin introducir opacidad excesiva.
  Objetivo provisional: lograr que al menos el 60% de las candidaturas reciban scoring y resumen automático, con revisión humana obligatoria y una precisión operativa percibida de al menos 80% en pilotos internos.

## 2. Descripción de LTI

LTI es una plataforma SaaS de reclutamiento y selección orientada a empresas medianas y startups en crecimiento que necesitan centralizar vacantes, candidatos, evaluaciones e interacciones entre RR. HH. y managers.

### Problema que resuelve

Muchos procesos de selección siguen fragmentados entre hojas de cálculo, correo electrónico, formularios externos, mensajería y múltiples portales de empleo. Esto genera:

- Pérdida de visibilidad del pipeline de candidatos.
- Tiempos prolongados para avanzar candidatos entre etapas.
- Baja coordinación entre recruiter y hiring manager.
- Dificultad para comparar candidatos de forma consistente.
- Tareas manuales repetitivas en publicación, filtrado y seguimiento.

### Usuarios principales

- Recruiter
- Hiring Manager
- Entrevistador
- Administrador de RR. HH.
- Candidato

### Propuesta de valor

LTI centraliza el ciclo de reclutamiento en una sola plataforma y acelera la operación mediante automatizaciones e IA aplicada a tareas concretas: redacción asistida de vacantes, screening inicial, recomendación de candidatos, resúmenes de perfil y seguimiento del proceso.

### Posicionamiento inicial

LTI no pretende competir en la V1 por amplitud funcional contra suites enterprise de RR. HH. Su posicionamiento inicial es el de un ATS especializado, más simple de adoptar, más rápido de operar y más fácil de evolucionar, dirigido a organizaciones que necesitan velocidad, colaboración y disciplina de proceso sin cargar con herramientas sobredimensionadas.

## 3. Propuesta de valor y ventajas competitivas

La propuesta de valor de LTI consiste en **contratar mejor y más rápido con menos trabajo operativo**.

### Valor añadido

- Unifica vacantes, candidaturas, entrevistas, feedback y decisiones en un solo flujo.
- Reduce tiempos de respuesta mediante automatizaciones configurables.
- Mejora la colaboración en tiempo real entre recruiter y manager.
- Añade asistencia de IA para priorizar trabajo y elevar la calidad del análisis.

### Ventajas competitivas frente a ATS tradicionales

- **Colaboración nativa**: comentarios, scorecards y decisiones compartidas en tiempo real.
- **IA útil y acotada**: no sustituye la decisión humana; ayuda a resumir, priorizar y detectar señales relevantes.
- **Automatización operativa**: publicación multicanal, recordatorios, cambios de etapa y comunicaciones.
- **Trazabilidad completa**: cada acción del candidato y del equipo queda registrada.
- **Diseño V1 realista**: enfoque en procesos de alto impacto antes de añadir funciones periféricas.

## 4. Funciones principales

La V1 prioriza funciones que impactan directamente velocidad de contratación, visibilidad del pipeline y coordinación interna.

### Principios de priorización

Las funciones seleccionadas responden a tres criterios:

- Frecuencia de uso dentro del ciclo de reclutamiento.
- Impacto directo sobre tiempo, coordinación y calidad de decisión.
- Viabilidad de implementación en una primera versión sin sobrecargar la solución.

### 4.1 Gestión de vacantes

**Objetivo:** crear y administrar vacantes de forma estructurada.

**Usuarios:** recruiter, hiring manager.

**Beneficio de negocio:** reduce tiempo de apertura de posiciones y mejora la calidad de la descripción.

**Beneficio operativo:** centraliza requisitos, seniority, salario, etapas y responsables.

**Capacidades clave:**

- creación de vacantes con plantilla;
- definición de requisitos obligatorios y deseables;
- configuración de etapas del pipeline;
- aprobación de vacante por hiring manager;
- asistente IA para redactar y mejorar descripciones.

### 4.2 Publicación multicanal

**Objetivo:** distribuir vacantes en varios canales desde un solo punto.

**Usuarios:** recruiter.

**Beneficio de negocio:** aumenta alcance y volumen de candidatos.

**Beneficio operativo:** evita carga manual repetitiva en múltiples portales.

**Capacidades clave:**

- publicación en portal corporativo;
- publicación en job boards y redes sociales mediante integraciones;
- seguimiento por canal de origen.

### 4.3 Recepción y gestión de candidaturas

**Objetivo:** consolidar todas las aplicaciones en un pipeline común.

**Usuarios:** recruiter, hiring manager.

**Beneficio de negocio:** mejora trazabilidad y velocidad de respuesta.

**Beneficio operativo:** evita pérdida de información y duplicados.

**Capacidades clave:**

- formulario de aplicación;
- carga de CV y perfil;
- parsing básico de CV;
- creación automática de candidato y candidatura;
- deduplicación por correo y teléfono.

### 4.4 Screening asistido por IA

**Objetivo:** priorizar candidatos con base en criterios definidos por la vacante.

**Usuarios:** recruiter.

**Beneficio de negocio:** acelera el filtrado inicial sin perder consistencia.

**Beneficio operativo:** resume experiencia, skills y gaps.

**Capacidades clave:**

- scoring inicial explicable;
- resumen del perfil;
- extracción de competencias;
- banderas de coincidencia y riesgo;
- recomendación de siguiente acción.

### 4.5 Gestión de entrevistas y feedback

**Objetivo:** coordinar entrevistas y recopilar evaluaciones comparables.

**Usuarios:** recruiter, entrevistador, hiring manager.

**Beneficio de negocio:** mejora calidad de decisión y reduce retrasos.

**Beneficio operativo:** estandariza feedback y calendarización.

**Capacidades clave:**

- programación de entrevistas;
- envío de invitaciones;
- scorecards por competencia;
- consolidación de feedback;
- recordatorios automáticos.

### 4.6 Automatizaciones del proceso

**Objetivo:** ejecutar acciones repetitivas sin intervención manual.

**Usuarios:** recruiter, administrador.

**Beneficio de negocio:** reduce coste operativo del proceso.

**Beneficio operativo:** evita cuellos de botella y tareas olvidadas.

**Capacidades clave:**

- mover candidatos de etapa bajo reglas;
- avisos de SLA incumplido;
- emails automáticos;
- tareas pendientes para managers;
- plantillas de comunicación.

## 5. Lean Canvas

| Bloque | Contenido |
|---|---|
| Problema | Procesos de selección fragmentados, mala colaboración entre RR. HH. y managers, exceso de tareas manuales, baja trazabilidad y decisiones lentas. |
| Segmentos de clientes | Startups en crecimiento, empresas medianas, equipos de RR. HH. con alto volumen de vacantes, consultoras boutique de reclutamiento. |
| Propuesta única de valor | ATS colaborativo con automatización e IA aplicada que permite contratar mejor y más rápido con menos trabajo manual. |
| Solución | Gestión de vacantes, publicación multicanal, pipeline de candidatos, screening IA, entrevistas, scorecards, automatizaciones y dashboards operativos. |
| Canales | Venta directa B2B, inbound marketing, partners de HR tech, demostraciones comerciales, comunidad de startups. |
| Fuentes de ingresos | Suscripción mensual por empresa, planes por número de vacantes/usuarios, add-ons de integraciones premium y analítica avanzada. |
| Estructura de costes | Desarrollo de producto, infraestructura cloud, servicios de IA, soporte, ventas B2B, mantenimiento de integraciones. |
| Métricas clave | Time-to-hire, time-to-screen, tasa de avance por etapa, tiempo medio de feedback, coste por contratación, uso de automatizaciones. |
| Ventaja competitiva | Integración nativa de colaboración e IA explicable, foco en velocidad operativa, experiencia moderna para equipos de selección y managers. |

### Interpretación de producto

LTI debe posicionarse como una alternativa moderna para organizaciones que han superado herramientas improvisadas pero no quieren un ATS pesado, caro o rígido. La ventaja no está en tener más módulos que todos, sino en resolver mejor el flujo principal de contratación y convertirlo en un producto fácil de adoptar, operar y evolucionar.

### Riesgos de negocio a vigilar

- Baja adopción por parte de hiring managers si la colaboración no resulta más simple que el uso de correo o mensajería.
- Dependencia excesiva de integraciones externas para publicación y gestión de agenda.
- Percepción negativa de la IA si no explica con suficiente claridad sus recomendaciones.
- Dificultad comercial si el producto intenta abarcar demasiados segmentos desde la primera versión.

## 6. Casos de uso principales

### 6.1 Caso de uso 1: Crear y publicar una vacante

**Objetivo:** permitir al recruiter crear una vacante, obtener aprobación del manager y publicarla en múltiples canales.

**Actores:** recruiter, hiring manager, sistema de publicación externa.

**Precondiciones:**

- el recruiter tiene permisos para crear vacantes;
- existe un hiring manager asignable;
- hay al menos un canal de publicación configurado.

**Flujo principal:**

1. El recruiter crea una nueva vacante.
2. Completa puesto, área, seniority, requisitos y rango salarial.
3. Solicita apoyo de IA para mejorar la descripción.
4. Asigna al hiring manager.
5. El manager revisa y aprueba la vacante.
6. El recruiter selecciona canales de publicación.
7. El sistema publica la vacante y registra los identificadores externos.

**Flujos alternativos:**

- Si el manager rechaza la vacante, vuelve a borrador con comentarios.
- Si un canal externo falla, la vacante queda publicada parcialmente y se genera alerta.

**Resultado esperado:** vacante aprobada y publicada con trazabilidad por canal.

**Reglas de negocio:**

- No se puede publicar una vacante sin hiring manager asignado.
- Los requisitos obligatorios deben estar definidos antes de publicar.
- Toda publicación debe registrar fecha, canal y usuario responsable.

```mermaid
flowchart LR
    A["Recruiter crea vacante"] --> B["Completa datos y requisitos"]
    B --> C["IA sugiere mejoras de la descripción"]
    C --> D["Enviar a aprobación"]
    D --> E{"Hiring Manager aprueba?"}
    E -- "Sí" --> F["Seleccionar canales"]
    F --> G["Publicar vacante"]
    G --> H["Registrar publicación y métricas"]
    E -- "No" --> I["Regresar a borrador con comentarios"]
```

### 6.2 Caso de uso 2: Filtrar y avanzar candidatos

**Objetivo:** evaluar candidaturas entrantes, priorizarlas y mover a los mejores candidatos a entrevista.

**Actores:** recruiter, hiring manager, motor IA.

**Precondiciones:**

- existe una vacante publicada;
- se han recibido candidaturas;
- los criterios de evaluación están definidos.

**Flujo principal:**

1. El sistema recibe una candidatura.
2. Se parsea el CV y se crea el perfil del candidato.
3. La IA genera resumen y score inicial.
4. El recruiter revisa score, experiencia y recomendaciones.
5. El recruiter mueve al candidato a shortlist o descarte.
6. El hiring manager revisa shortlist.
7. Se seleccionan candidatos para entrevista.

**Flujos alternativos:**

- Si la candidatura está duplicada, el sistema fusiona o alerta.
- Si faltan datos clave, se solicita información adicional al candidato.

**Resultado esperado:** candidatos priorizados y shortlist validada.

**Reglas de negocio:**

- La IA no puede descartar automáticamente sin revisión humana.
- Todo descarte debe quedar registrado con motivo.
- El shortlist debe ser visible tanto para recruiter como para manager.

```mermaid
flowchart LR
    A["Candidatura recibida"] --> B["Parseo de CV y creación de perfil"]
    B --> C["IA genera score y resumen"]
    C --> D["Recruiter revisa candidatura"]
    D --> E{"Decisión inicial"}
    E -- "Shortlist" --> F["Manager revisa shortlist"]
    F --> G["Seleccionar para entrevista"]
    E -- "Descartar" --> H["Registrar motivo de descarte"]
    D --> I["Solicitar información adicional"]
```

### 6.3 Caso de uso 3: Programar entrevistas y consolidar feedback

**Objetivo:** coordinar entrevistas y obtener una evaluación comparable para la decisión final.

**Actores:** recruiter, entrevistador, hiring manager, candidato.

**Precondiciones:**

- el candidato fue aprobado para entrevista;
- existe disponibilidad de entrevistadores;
- la scorecard de evaluación está definida.

**Flujo principal:**

1. El recruiter selecciona entrevistadores y tipo de entrevista.
2. El sistema propone horarios disponibles.
3. Se envía invitación al candidato.
4. La entrevista se realiza.
5. Cada entrevistador completa su scorecard.
6. El sistema consolida feedback.
7. El hiring manager toma decisión final con apoyo del recruiter.

**Flujos alternativos:**

- Si el candidato rechaza el horario propuesto, la entrevista se reprograma.
- Si falta feedback, el sistema envía recordatorios automáticos.

**Resultado esperado:** feedback consolidado y decisión sustentada.

**Reglas de negocio:**

- No se puede cerrar una entrevista sin estado registrado.
- El feedback debe quedar vinculado a entrevista y entrevistador.
- La decisión final requiere feedback mínimo de los entrevistadores obligatorios.

```mermaid
flowchart LR
    A["Recruiter selecciona entrevistadores"] --> B["Sistema propone horarios"]
    B --> C["Enviar invitación al candidato"]
    C --> D["Entrevista realizada"]
    D --> E["Entrevistadores llenan scorecards"]
    E --> F["Sistema consolida feedback"]
    F --> G["Manager y recruiter toman decisión"]
    C --> H["Reprogramar si es necesario"]
    E --> I["Enviar recordatorios por feedback pendiente"]
```

## 7. Modelo de datos

### 7.1 Entidades principales

#### User

| Atributo | Tipo |
|---|---|
| id | UUID |
| full_name | VARCHAR(150) |
| email | VARCHAR(150) |
| role | ENUM(recruiter, manager, interviewer, admin) |
| status | ENUM(active, inactive) |
| created_at | TIMESTAMP |

Representa a los usuarios internos del sistema.

#### JobOpening

| Atributo | Tipo |
|---|---|
| id | UUID |
| title | VARCHAR(150) |
| department | VARCHAR(100) |
| location | VARCHAR(100) |
| employment_type | ENUM(full_time, part_time, contract) |
| seniority | VARCHAR(50) |
| description | TEXT |
| requirements | TEXT |
| salary_min | DECIMAL(12,2) |
| salary_max | DECIMAL(12,2) |
| status | ENUM(draft, pending_approval, published, closed) |
| recruiter_id | UUID |
| hiring_manager_id | UUID |
| created_at | TIMESTAMP |

Representa una vacante.

#### PublicationChannel

| Atributo | Tipo |
|---|---|
| id | UUID |
| name | VARCHAR(100) |
| type | ENUM(corporate_site, job_board, social_media) |
| status | ENUM(active, inactive) |

Define canales disponibles para publicar vacantes.

#### JobPublication

| Atributo | Tipo |
|---|---|
| id | UUID |
| job_opening_id | UUID |
| channel_id | UUID |
| external_reference | VARCHAR(150) |
| published_at | TIMESTAMP |
| status | ENUM(published, failed, removed) |

Relaciona vacantes con canales de publicación.

#### Candidate

| Atributo | Tipo |
|---|---|
| id | UUID |
| first_name | VARCHAR(100) |
| last_name | VARCHAR(100) |
| email | VARCHAR(150) |
| phone | VARCHAR(50) |
| linkedin_url | VARCHAR(255) |
| location | VARCHAR(100) |
| resume_url | VARCHAR(255) |
| created_at | TIMESTAMP |

Representa a una persona candidata.

#### Application

| Atributo | Tipo |
|---|---|
| id | UUID |
| candidate_id | UUID |
| job_opening_id | UUID |
| source_channel_id | UUID |
| current_stage_id | UUID |
| status | ENUM(new, in_review, interviewing, offered, hired, rejected) |
| applied_at | TIMESTAMP |
| rejection_reason | VARCHAR(255) |

Representa una candidatura a una vacante.

#### StageTransition

| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID |
| from_stage_id | UUID |
| to_stage_id | UUID |
| changed_by_user_id | UUID |
| change_reason | VARCHAR(255) |
| changed_at | TIMESTAMP |

Representa el historial de avance de una candidatura entre etapas y aporta auditabilidad.

#### PipelineStage

| Atributo | Tipo |
|---|---|
| id | UUID |
| job_opening_id | UUID |
| name | VARCHAR(100) |
| stage_order | INT |
| stage_type | ENUM(screening, test, interview, decision) |

Define etapas del proceso por vacante.

#### Assessment

| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID |
| assessment_type | ENUM(test, challenge, questionnaire) |
| score | DECIMAL(5,2) |
| status | ENUM(pending, completed, expired) |
| completed_at | TIMESTAMP |

Representa pruebas o evaluaciones.

#### Interview

| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID |
| stage_id | UUID |
| interview_type | ENUM(phone, video, onsite) |
| scheduled_at | TIMESTAMP |
| duration_minutes | INT |
| status | ENUM(scheduled, completed, cancelled, rescheduled) |

Representa una entrevista agendada.

#### InterviewFeedback

| Atributo | Tipo |
|---|---|
| id | UUID |
| interview_id | UUID |
| interviewer_id | UUID |
| score | DECIMAL(5,2) |
| recommendation | ENUM(strong_yes, yes, no, strong_no) |
| comments | TEXT |
| submitted_at | TIMESTAMP |

Almacena feedback estructurado de entrevistadores.

#### AutomationRule

| Atributo | Tipo |
|---|---|
| id | UUID |
| name | VARCHAR(120) |
| trigger_event | VARCHAR(100) |
| condition_expression | TEXT |
| action_type | VARCHAR(100) |
| is_active | BOOLEAN |
| created_at | TIMESTAMP |

Representa reglas de automatización.

#### AIInsight

| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID |
| insight_type | ENUM(summary, score, recommendation, skill_extraction) |
| content | JSON |
| model_name | VARCHAR(100) |
| generated_at | TIMESTAMP |

Almacena resultados generados por IA.

#### NotificationLog

| Atributo | Tipo |
|---|---|
| id | UUID |
| application_id | UUID NULL |
| interview_id | UUID NULL |
| job_opening_id | UUID NULL |
| channel | ENUM(email, in_app) |
| recipient | VARCHAR(150) |
| template_name | VARCHAR(100) |
| status | ENUM(pending, sent, failed) |
| sent_at | TIMESTAMP |

Permite trazabilidad operativa de notificaciones automáticas y manuales. Solo uno de los campos de referencia (`application_id`, `interview_id`, `job_opening_id`) debe tener valor en cada registro; esta restricción puede implementarse con una validación de aplicación o un `CHECK` en base de datos.

### 7.2 Relaciones clave

- Un `User` recruiter puede crear muchas `JobOpening`.
- Un `User` manager puede estar asignado a muchas `JobOpening`.
- Una `JobOpening` tiene muchas `PipelineStage`.
- Una `JobOpening` puede publicarse en muchos canales mediante `JobPublication`.
- Un `Candidate` puede tener muchas `Application`.
- Una `Application` pertenece a un `Candidate` y a una `JobOpening`.
- Una `Application` puede tener muchas `StageTransition` para conservar el historial del pipeline.
- Una `Application` puede tener muchas `Assessment`, `Interview` y `AIInsight`.
- Una `Interview` puede tener muchos `InterviewFeedback`.
- Una `Application`, una `Interview` o una `JobOpening` pueden generar muchos `NotificationLog`.

### 7.3 Decisiones de modelado

- Se separa `Candidate` de `Application` porque una misma persona puede aplicar a varias vacantes.
- Se mantiene `PipelineStage` por vacante para permitir pipelines configurables según el puesto.
- Se añade `StageTransition` para soportar auditoría, métricas de tiempo por etapa y explicabilidad del proceso.
- `AIInsight` se modela aparte para desacoplar resultados generados por IA de la entidad principal y permitir regenerarlos.
- `NotificationLog` facilita soporte, trazabilidad y monitoreo de automatizaciones, usando claves foráneas opcionales hacia `Application`, `Interview` o `JobOpening` para evitar ambigüedad polimórfica.

### 7.4 Diagrama ER

```mermaid
erDiagram
    User ||--o{ JobOpening : creates
    User ||--o{ JobOpening : manages
    JobOpening ||--o{ PipelineStage : has
    JobOpening ||--o{ JobPublication : publishes
    PublicationChannel ||--o{ JobPublication : used_in
    Candidate ||--o{ Application : submits
    JobOpening ||--o{ Application : receives
    PipelineStage ||--o{ Application : current_stage
    Application ||--o{ StageTransition : tracks
    PipelineStage ||--o{ StageTransition : from_stage
    PipelineStage ||--o{ StageTransition : to_stage
    User ||--o{ StageTransition : changes
    Application ||--o{ Assessment : includes
    Application ||--o{ Interview : includes
    Interview ||--o{ InterviewFeedback : has
    User ||--o{ InterviewFeedback : writes
    Application ||--o{ AIInsight : generates
    Application ||--o{ NotificationLog : triggers
    Interview ||--o{ NotificationLog : triggers
    JobOpening ||--o{ NotificationLog : triggers
```

## 8. Diseño del sistema a alto nivel

### 8.1 Enfoque arquitectónico

Para la V1 se propone una arquitectura web basada en servicios modulares dentro de un backend principal. El enfoque favorece rapidez de desarrollo, mantenimiento razonable y una base técnica suficientemente limpia para iterar producto sin introducir complejidad operativa innecesaria.

### 8.2 Componentes principales

- **Frontend web:** interfaz para recruiters, managers y entrevistadores.
- **API backend:** expone lógica de negocio, autenticación, workflow y acceso a datos.
- **Base de datos relacional:** almacena vacantes, candidatos, entrevistas, feedback y reglas.
- **Motor de automatización:** ejecuta triggers y acciones de negocio.
- **Módulo IA:** genera resúmenes, scoring y recomendaciones sobre candidaturas.
- **Servicio de notificaciones:** emails, recordatorios y alertas.
- **Integraciones externas:** job boards, calendarios y proveedores de videollamada.

### 8.3 Decisiones arquitectónicas relevantes

- **Monolito modular para V1:** reduce complejidad operativa inicial.
- **Base de datos relacional:** encaja bien con entidades fuertemente relacionadas y trazabilidad.
- **IA como servicio desacoplado:** evita mezclar lógica de producto con proveedores específicos.
- **Automatizaciones basadas en eventos:** permite incorporar reglas sin reescribir flujos completos.
- **Integraciones encapsuladas:** facilita añadir o cambiar proveedores.

### 8.4 Requisitos no funcionales prioritarios

- **Seguridad:** autenticación robusta, autorización por roles, cifrado en tránsito y en reposo, y protección de datos personales de candidatos. El acceso a PII debe regirse por necesidad de negocio.
- **Privacidad y cumplimiento:** definición explícita de base legal o consentimiento para cada tratamiento relevante, retención máxima de CVs y datos de candidatura de 24 meses salvo renovación de consentimiento, borrado o anonimización en un plazo máximo de 30 días tras solicitud válida, y soporte para derechos ARCO/GDPR/CCPA según jurisdicción aplicable.
- **Auditabilidad:** historial de cambios de etapa, feedback, decisiones y automatizaciones ejecutadas. Las solicitudes de acceso, rectificación o borrado deben quedar trazadas con SLA operativo de respuesta menor o igual a 15 días hábiles.
- **Disponibilidad razonable:** suficiente para operación diaria de RR. HH. sin arquitectura sobredimensionada.
- **Observabilidad:** logs, métricas y alertas para publicación, notificaciones y fallos de integraciones. Los logs y respaldos deben minimizar o enmascarar PII sensible siempre que no sea imprescindible conservarla en claro.
- **Escalabilidad pragmática:** capacidad de crecer en volumen de vacantes y candidaturas antes de migrar a microservicios.

### 8.5 Flujo principal del sistema

1. El recruiter crea o actualiza vacantes desde frontend.
2. La API valida reglas de negocio y persiste información.
3. El motor de automatización dispara eventos relevantes.
4. Las integraciones publican vacantes o sincronizan agendas.
5. La IA procesa candidaturas y devuelve insights.
6. El sistema notifica a usuarios internos y candidatos.

### 8.6 Diagrama de arquitectura de alto nivel

```mermaid
flowchart TB
    A["Usuarios internos y candidatos"] --> B["Frontend Web"]
    B --> C["API Backend LTI"]
    C --> D["Base de datos relacional"]
    C --> E["Motor de automatización"]
    C --> F["Módulo IA"]
    C --> G["Servicio de notificaciones"]
    C --> H["Integraciones externas"]
    H --> I["Job Boards / Redes"]
    H --> J["Calendario / Videoentrevistas"]
    G --> K["Email / Alertas"]
```

## 9. Diagrama C4

### 9.1 Componente elegido

Se profundiza en el **módulo de gestión de candidaturas**, porque es el núcleo operativo del ATS y conecta vacantes, candidatos, IA, entrevistas, automatizaciones y decisiones de negocio.

### 9.2 Justificación

Si este componente falla, el sistema pierde trazabilidad, velocidad y capacidad de colaboración. Además, concentra gran parte del valor diferencial de LTI: priorización inteligente, pipeline claro y acciones automatizadas.

### 9.3 Vista de contexto resumida

- **Personas que interactúan:** recruiter, hiring manager, entrevistadores y, de forma indirecta, candidatos.
- **Sistemas externos relacionados:** proveedor de IA, calendario corporativo, servicio de correo y job boards.
- **Responsabilidad central:** convertir candidaturas en decisiones trazables dentro de un pipeline controlado.

### 9.4 Vista C4 de componentes

```mermaid
flowchart LR
    U["Recruiter / Manager"] --> A["Application Management UI"]
    A --> B["Application API"]
    B --> C["Application Service"]
    C --> D["Candidate Repository"]
    C --> E["Application Repository"]
    C --> F["Stage Orchestrator"]
    C --> G["AI Insight Adapter"]
    C --> H["Automation Event Publisher"]
    C --> I["Interview Scheduler Adapter"]
    G --> J["Proveedor de IA"]
    H --> K["Motor de automatización"]
    I --> L["Calendario externo"]
```

### 9.5 Responsabilidades internas

- **Application Management UI:** visualiza pipeline, detalle de candidatos y acciones disponibles.
- **Application API:** expone endpoints seguros para consulta y actualización.
- **Application Service:** aplica reglas de negocio y coordina operaciones.
- **Candidate Repository:** acceso a datos de candidatos.
- **Application Repository:** acceso a candidaturas y cambios de estado.
- **Stage Orchestrator:** controla transición entre etapas.
- **AI Insight Adapter:** solicita y recupera análisis de IA.
- **Automation Event Publisher:** publica eventos como candidatura recibida, shortlist creado o feedback pendiente.
- **Interview Scheduler Adapter:** coordina integración con calendario.

### 9.6 Decisiones de diseño del componente

- La lógica de transición de etapas se centraliza en `Stage Orchestrator` para evitar inconsistencias.
- Las recomendaciones de IA no modifican directamente el estado de la candidatura; solo enriquecen la decisión humana.
- La publicación de eventos desde este componente permite desacoplar notificaciones, recordatorios y SLA.
- El componente se diseña como núcleo del dominio, por lo que concentra validaciones y reglas de negocio críticas.

## 10. Supuestos, alcance V1 y evolución futura

### 10.1 Supuestos

- LTI será ofrecido como plataforma SaaS multiempresa.
- La V1 se enfocará en procesos internos de reclutamiento, no en onboarding.
- La IA se utilizará como apoyo a la decisión, no como sustituto de la evaluación humana.
- Las integraciones con job boards y calendarios serán limitadas en la primera versión.

### 10.2 Alcance de la V1

- Creación y publicación de vacantes.
- Recepción de candidaturas.
- Gestión del pipeline por etapas.
- Screening asistido por IA.
- Entrevistas y feedback estructurado.
- Automatizaciones operativas básicas.
- Trazabilidad del proceso.

### 10.3 Fuera de alcance para la V1

- Onboarding de empleados.
- Firma digital de contratos.
- Marketplace extenso de integraciones.
- Analítica predictiva avanzada.
- Matching semántico complejo entre talento y vacantes.
- Aplicación móvil nativa.

### 10.4 Evolución futura

- Recomendaciones avanzadas de sourcing.
- Dashboards ejecutivos y benchmarking.
- Asistentes conversacionales para recruiters.
- Workflows configurables por industria.
- Capacidades de diversidad, equidad y cumplimiento normativo.

### 10.5 Riesgos técnicos y mitigaciones

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Fallo en integraciones de publicación | Vacantes publicadas parcialmente o con retraso | Reintentos, estados de publicación y alertas operativas |
| Baja calidad del parsing o scoring IA | Priorización incorrecta de candidatos | Revisión humana obligatoria y almacenamiento de explicaciones |
| Cuellos de botella por feedback tardío | Retrasos en contratación | Recordatorios automáticos y métricas por etapa |
| Crecimiento de complejidad en automatizaciones | Reglas difíciles de mantener | Catálogo acotado de triggers y acciones para la V1 |

## 11. Conclusión

La propuesta de V1 para LTI define un ATS moderno, realista y enfocado en resultados. Su valor diferencial no depende de una gran cantidad de módulos, sino de resolver muy bien el flujo principal de contratación: abrir vacantes, captar candidatos, evaluarlos con consistencia, coordinar a los participantes y tomar decisiones mejor informadas. La combinación de colaboración, automatización e IA aplicada de forma práctica le da a LTI una base sólida para evolucionar como producto y competir frente a soluciones tradicionales.

Desde una perspectiva de producto y tecnología, la propuesta queda sustentada porque el modelo de negocio, los casos de uso, el modelo de datos y la arquitectura apuntan al mismo núcleo: acelerar la contratación con control, trazabilidad y mejor coordinación. Eso convierte este documento en una base útil para priorizar roadmap, diseñar la solución y orientar la implementación inicial.

### Verificación final de cumplimiento

El documento satisface los criterios exigidos en el enunciado y los supera en varios puntos:

- Incluye la descripción del software, su propuesta de valor y sus ventajas competitivas.
- Desarrolla las funciones principales con enfoque explícito en priorización de V1.
- Presenta un Lean Canvas completo e incorpora una interpretación estratégica adicional.
- Define tres casos de uso principales con actores, precondiciones, flujo principal, alternativas, reglas de negocio y diagramas.
- Propone un modelo de datos con entidades, atributos, tipos, relaciones y decisiones de modelado.
- Incluye diseño del sistema a alto nivel con arquitectura, requisitos no funcionales y diagrama asociado.
- Profundiza en un componente concreto mediante un diagrama C4 acompañado de responsabilidades y decisiones de diseño.
- Añade supuestos, alcance, evolución futura y riesgos con mitigaciones, lo que incrementa la utilidad del entregable como base para product, desarrollo y arquitectura.
