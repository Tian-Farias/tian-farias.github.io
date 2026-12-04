---
title: "Qué modelo de IA usar para cada tarea (o cómo no quemar la suscripción en un mes)"
author: Cristian
description: "Haiku, Sonnet, Opus o Fable. Una guía práctica para elegir el modelo según la tarea y ahorrar cuota en trabajos que un modelo chico resuelve igual de bien."
categories: [IA, Agentes]
tags: [ia, llm, claude, agentes, costos, modelos]
toc: true
comments: true
image:
  path: /assets/img/modelo-por-tarea.webp
  alt: "Escalera de modelos de IA de Haiku a Fable, con el patrón de coordinador y obreros para enjambres de agentes"
---

Hace poco me contaron un caso que me dejó pensando. En una empresa, alguien de un área no técnica, muy entusiasta de la IA, armó un enjambre de agentes para buscar información en internet. Todos los agentes corrían sobre el modelo más potente disponible. Al poco tiempo vivía con las suscripciones al tope, mientras un equipo que programa el día entero trabajaba tranquilo con un plan más chico y le sobraba cuota.

La idea del enjambre era buena. El problema estaba en el modelo elegido para cada agente.

Este post nace de eso. Es una guía para elegir el modelo según la tarea, pensada para cualquiera que use IA en el trabajo, programe o no.

## El modelo grande cuesta más por cada respuesta

Cada modelo consume la cuota a un ritmo distinto. Los más grandes razonan más antes de responder, generan más texto interno y tardan más. Esa capacidad sirve cuando el problema es difícil, y es plata botada cuando la tarea es copiar un nombre y un cargo a una planilla.

En una conversación normal, elegir un modelo de más es un gasto pequeño. En un agente la tarea se repite decenas o cientos de veces. En un enjambre, eso se multiplica por cada agente. Ahí la elección del modelo marca la diferencia entre una suscripción que alcanza para todo el mes y una que se agota a mitad de semana.

Mandar a Fable a buscar y copiar datos de páginas web es como pedirle a un Magos del Adeptus Mechanicus que apriete tornillos: lo hace impecable, con letanías incluidas, y te cobra la ceremonia completa.

## La escalera de modelos

Pienso los modelos como una escalera. Cada escalón sabe hacer lo mismo que el anterior, pero más caro y más lento. Conviene quedarse en el escalón más bajo que resuelve bien la tarea.

| Modelo | Para qué lo uso | Ejemplos fuera del código |
|---|---|---|
| **Claude Haiku 5.5** | Preparación y trabajo repetitivo | Clasificar correos, extraer nombre, cargo y empresa de un texto, ordenar listas, resumir actas cortas |
| **Claude Sonnet 5.5** | El trabajo de todos los días | Redactar una propuesta, analizar una planilla, revisar un documento, programar |
| **Claude Opus 5.5** | Problemas con muchas piezas | Diseñar una arquitectura, armar un plan con dependencias, analizar un documento largo con información contradictoria |
| **Claude Fable 5.2** | Razonamiento especialmente exigente | Los casos donde Opus ya se quedó corto |
{: .tabla-ajustada }

Fuera de Anthropic, GPT-Codex de OpenAI está bien considerado para refactorizar varios archivos a la vez y para ejecuciones largas con agentes. La escalera funciona igual con cualquier proveedor: cada uno tiene su modelo chico, su modelo del día a día y su modelo pesado.

Fíjate en algo: la mayoría de las tareas de una oficina caen en los dos primeros escalones. Buscar información, ordenar datos o resumir reuniones son tareas de Haiku. Escribir el correo de seguimiento con buen criterio es tarea de Sonnet. Opus y Fable aparecen cuando hay que pensar algo que nadie ha resuelto antes.

## Cómo decido qué modelo usar

Estas son las preguntas que me hago antes de lanzar algo:

1. **¿La tarea se repite muchas veces?** Pruébala primero con Haiku. Si el resultado es bueno en diez casos, probablemente lo será en mil.
2. **¿Requiere criterio o solo seguir un formato?** Seguir un formato es Haiku. Criterio de negocio, redacción con matices o análisis es Sonnet.
3. **¿Hay muchas piezas que se afectan entre sí?** Ahí subo a Opus.
4. **¿Opus falló de verdad?** Recién entonces pruebo Fable.

La regla corta: parte abajo y sube un escalón solo cuando el resultado lo justifique. Al revés, partiendo desde Fable, nunca te vas a enterar de que Haiku lo hacía igual de bien.

## Enjambres: jefe grande, obreros chicos

Un enjambre de agentes tiene dos tipos de trabajo. Uno es decidir qué hacer: dividir el problema, revisar resultados, juntar todo al final. El otro es ejecutar: leer una página, extraer datos, escribir una fila.

El patrón que me funciona es usar un modelo grande para coordinar y modelos chicos para ejecutar. El coordinador corre pocas veces y necesita pensar. Los obreros corren muchas veces y necesitan ser rápidos y baratos.

En la app de Claude el modelo se elige en el selector antes de empezar la conversación. En Claude Code puedes cambiarlo con el comando `/model` y, lo más útil para enjambres, fijar el modelo de cada subagente en su definición. Por ejemplo, un archivo `.claude/agents/extractor.md`:

```markdown
---
name: extractor
description: Extrae datos estructurados (nombre, cargo, empresa) desde textos. Úsalo para tareas repetitivas de extracción y clasificación.
model: haiku
tools: Read, Write
---

Recibes un texto y devuelves una línea CSV con nombre, cargo y empresa.
Si un dato no aparece en el texto, deja el campo vacío. No inventes datos.
```

Con eso, la sesión principal puede correr en Opus o Sonnet y delegar el trabajo repetitivo a un subagente que siempre usa Haiku.

## Revisión humana con cualquier modelo

Hay una regla que aplica a todos los escalones: revisión humana, pruebas y validación. Un modelo chico se equivoca más en tareas difíciles, y uno grande también se equivoca, solo que con más seguridad. Si un agente te entrega cien filas de datos, revisa una muestra antes de usarlas. Si te entrega un correo, léelo antes de mandarlo.

Elegir bien el modelo ahorra cuota. Revisar sus resultados te ahorra el papelón.
