# Prompts usados para LTI-JV

## Prompt inicial

```text
Quiero que actúes como un equipo senior formado por Product Manager, Business Analyst, Software Architect y Data Architect. Tu trabajo es diseñar y documentar la primera versión de un sistema llamado LTI.

Contexto del proyecto:
LTI es una startup que quiere desarrollar el ATS (Applicant Tracking System) del futuro. A día de hoy no existe producto, así que lo que necesito es una propuesta inicial muy bien pensada, coherente y defendible, tanto desde negocio como desde producto, desarrollo y arquitectura.

No quiero una respuesta superficial ni genérica. Tampoco quiero una solución inflada, futurista o tipo enterprise imposible de ejecutar para una primera versión. Quiero una propuesta realista, bien aterrizada y con criterio de producto.

El sistema debe sobresalir especialmente en estos ejes:
1. Eficiencia para equipos de HR.
2. Colaboración en tiempo real entre recruiters y hiring managers.
3. Automatizaciones que reduzcan trabajo operativo.
4. Asistencia de IA aplicada de forma práctica a tareas de reclutamiento y selección.

Ten en cuenta el flujo típico de un ATS:
- creación de vacantes;
- publicación en job boards, portal corporativo y redes sociales;
- recepción de candidaturas;
- revisión de aplicaciones;
- realización de pruebas o evaluaciones;
- entrevistas;
- selección y contratación.

Necesito que generes un documento completo en español, en formato Markdown, con tono profesional y claro. Debe sentirse como un entregable serio que pueda servir al equipo de product, devs y arquitectura para alinear criterios y convertir esta visión en una primera versión del sistema.

Quiero que el documento esté centrado en una V1 realista. Si en algún punto existen muchas posibilidades, elige una, justifícala brevemente y mantén consistencia con esa decisión hasta el final.

El documento debe incluir obligatoriamente:

1. Introducción.
2. Descripción breve del software LTI.
3. Problema que resuelve.
4. Usuarios principales.
5. Propuesta de valor, valor añadido y ventajas competitivas.
6. Objetivos de negocio de la V1.
7. Criterios de éxito del producto.
8. Explicación de las funciones principales priorizadas para una V1.
9. Lean Canvas completo en tabla Markdown.
10. Descripción de los 3 casos de uso principales, y para cada uno:
   - objetivo;
   - actores;
   - precondiciones;
   - flujo principal;
   - flujos alternativos o excepciones;
   - resultado esperado;
   - reglas de negocio;
   - diagrama asociado.
11. Modelo de datos con entidades, atributos, tipos y relaciones.
12. Decisiones de modelado de datos.
13. Diagrama ER en Mermaid.
14. Diseño del sistema a alto nivel, explicado y con diagrama.
15. Componentes principales del sistema.
16. Decisiones arquitectónicas relevantes.
17. Requisitos no funcionales prioritarios.
18. Diagrama C4 en profundidad de un componente clave.
19. Supuestos.
20. Alcance de la V1.
21. Funcionalidades fuera de alcance.
22. Evolución futura.
23. Riesgos de negocio o técnicos relevantes, junto con mitigaciones si aplica.
24. Conclusión.
25. Si aporta valor, una validación breve de por qué la propuesta está bien alineada con una V1 de producto y con una implementación realista.

Instrucciones clave:
- Mantén coherencia entre propuesta de valor, funciones, casos de uso, modelo de datos y arquitectura.
- No metas funcionalidades de relleno solo para “hacerlo ver grande”.
- La IA debe aportar valor real, por ejemplo en screening, resúmenes, recomendaciones o automatización de tareas concretas.
- La automatización también debe ser realista y útil, no decorativa.
- Justifica brevemente las decisiones importantes.
- Declara supuestos cuando falte información.
- Evita contradicciones entre el alcance de V1 y la arquitectura propuesta.
- Prioriza claridad, profundidad y consistencia por encima de cantidad.
- Piensa el documento como una base de trabajo útil para el equipo, no solo como una entrega teórica.

Sobre el modelo de datos:
- Incluye entidades clave del dominio ATS.
- Añade atributos con nombre y tipo de dato.
- Incluye relaciones importantes.
- Si lo consideras necesario, incluye entidades de trazabilidad como cambios de etapa, logs o resultados de IA para que el diseño quede más sólido.

Sobre la arquitectura:
- Debe ser realista para una startup.
- Debe permitir evolución futura sin sobrediseñar la V1.
- Si optas por monolito modular, justifícalo.
- Si incluyes IA e integraciones externas, explica claramente cómo encajan en el sistema.

Sobre el estilo:
- Escribe en español.
- Usa Markdown limpio y bien organizado.
- Usa Mermaid para diagramas.
- Evita frases vacías, marketing inflado o generalidades sin sustancia.
- El resultado debe parecer listo para copiar directamente a un archivo final y suficientemente claro para que product y devs puedan usarlo como referencia.

Estructura exacta esperada:
1. Introducción
2. Descripción de LTI
3. Propuesta de valor y ventajas competitivas
4. Funciones principales
5. Lean Canvas
6. Casos de uso principales
7. Modelo de datos
8. Diseño del sistema a alto nivel
9. Diagrama C4
10. Supuestos, alcance V1 y evolución futura
11. Conclusión

Importante:
- Si hay algo que no esté claro o que pueda cambiar de forma importante el resultado, pregúntame antes de asumir.
- No tomes decisiones relevantes por tu cuenta si primero puedes aclararlas conmigo; si no hay posibilidad de interacción, continúa de forma determinista con una sección final llamada "Supuestos y decisiones asumidas".
- En esa sección, lista cada supuesto utilizado, explica su impacto en el resultado y deja claro por qué fue necesario asumirlo.
- Quiero una respuesta desarrollada, no breve.
- El documento final debe sentirse por encima de lo mínimo esperado.
```

## Prompt de refinamiento

```text
Ahora quiero que revises el documento generado y lo mejores de forma crítica. No te limites a corregir estilo; quiero que lo eleves y lo hagas más útil para product, devs y arquitectura.

Revisa el documento con estos criterios:

1. Asegúrate de que realmente está enfocado en una V1 y no en una plataforma infinita o sobrediseñada.
2. Verifica que los 3 casos de uso elegidos sean de verdad los más importantes para una primera versión del producto.
3. Comprueba que el modelo de datos soporte correctamente esos casos de uso.
4. Revisa que la arquitectura de alto nivel sea coherente con una startup y con el alcance definido.
5. Refuerza la relación entre negocio, producto y diseño técnico.
6. Elimina cualquier parte genérica, repetitiva o poco accionable.
7. Mejora la redacción para que suene más madura, profesional y orientada a producto y tecnología.
8. Asegura que los diagramas Mermaid sean claros, sintácticamente consistentes y fáciles de reutilizar.
9. Revisa que la IA esté integrada de forma útil y realista.
10. Revisa que la automatización tenga valor operativo concreto.
11. Añade, si hace falta, criterios de éxito, riesgos, requisitos no funcionales o decisiones de modelado para que el documento quede más sólido y más accionable para el equipo.
12. Revisa que la conclusión no sea solo un cierre bonito, sino una síntesis defendible.

Después de revisar, devuelve una versión mejorada del documento completo en Markdown, lista para guardarse como LTI-JV.md.
```

## Prompt de validación final

```text
Quiero que actúes como un revisor exigente con mentalidad de producto, arquitectura y diseño de sistemas.

Evalúa el documento LTI-JV.md con esta checklist:

- claridad del problema y de la propuesta de valor;
- coherencia entre funciones, casos de uso, modelo de datos y arquitectura;
- calidad y utilidad del Lean Canvas;
- nivel de detalle suficiente, sin relleno;
- pertinencia del alcance V1;
- claridad de supuestos y límites del sistema;
- solidez del modelo de datos;
- viabilidad técnica de la arquitectura propuesta;
- uso correcto y útil de los diagramas;
- calidad de la argumentación;
- nivel profesional de la redacción;
- utilidad real del documento como guía para priorización e implementación.

Necesito que hagas lo siguiente:

1. Señala inconsistencias, debilidades u omisiones.
2. Di si alguna parte está demasiado genérica, poco defendible o fuera de alcance.
3. Indica si alguna decisión importante no está suficientemente justificada.
4. Verifica que el documento no solo cumpla el enunciado, sino que además resulte útil para orientar roadmap y decisiones técnicas.
5. Corrige directamente el documento si detectas oportunidades de mejora.

Devuélveme la versión final corregida y mejorada completa, en Markdown, manteniendo el nombre LTI-JV.md.
```
