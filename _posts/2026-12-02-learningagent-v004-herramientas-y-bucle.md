---
title: "Darle herramientas a un agente: el pedido que no puede quedar sin respuesta"
author: Cristian
description: "v004 deja que el modelo lea archivos y consulte la hora con un bucle de herramientas. Un pedido sin su resultado basta para que la API rechace la sesión."
date: 2026-12-02 09:00:00 -0300
categories: [IA]
tags: [LearningAgent, Agentes, LLM, litellm, Python, Herramientas]
toc: true
comments: true
image:
  path: /assets/img/learningagent-v004-herramientas-y-bucle.webp
  alt: "Apunte a mano en un cuaderno cuadriculado sobre lagent-v004: el modelo que solo conversa, la herramienta como función más descripción, el bucle de pedir, ejecutar y devolver entre el modelo y run_tool, el borrado del turno fallido para no dejar pedidos huérfanos y las tres alertas que quedan para v005"
---

> **Serie LearningAgent** · **Arco 2: de chat a agente**, capítulo 1 de 4 \\
> ← **Anterior:** {% include post-link.html slug="learningagent-v003-compactacion-de-memoria" text="v003, resumir antes de olvidar" %} \\
> → **Siguiente:** v005, guardrails (en preparación) \\
> [Repositorio en GitHub](https://github.com/Tian-Farias/LearningAgent)
{: .prompt-info }

## El problema que hereda

{% include post-link.html slug="learningagent-v003-compactacion-de-memoria" text="v003" %} cerró el **arco de la memoria**: el agente recuerda la conversación con un costo acotado. Pero todavía solo conversa. Si le pregunto qué dice un archivo, no puede abrirlo, y si le pregunto qué hora es, no tiene cómo saberlo. Solo conoce lo que vio al entrenarse y lo que yo le escribo.

Con [v004](https://github.com/Tian-Farias/LearningAgent/tree/main/lagent-v004) empieza el **arco 2, de chat a agente**. Sus cuatro capítulos persiguen la misma meta: que el agente pueda actuar, con límites, con evidencia de que terminó y con una memoria que puede consultar. Este capítulo consigue que actúe. Los siguientes le ponen límites (v005, guardrails), le exigen pruebas de que terminó en vez de creerle cuando dice que está listo (v006, sensores y gate) y le dan una herramienta para recuperar lo que la compactación resumió (v007, memoria consultable). Esa última es la salida que dejé abierta al cerrar el **arco de la memoria**.

La pregunta de este capítulo es cómo le doy al modelo una forma de actuar, si lo único que sabe hacer es devolver texto.

El capítulo completo está en el [README de v004](https://github.com/Tian-Farias/LearningAgent/blob/main/lagent-v004/README.md).

## Una herramienta es una función con una descripción

El modelo no ejecuta nada. Lo que hace es pedir: le cuento qué funciones tengo, y en vez de responder con texto puede responder con un pedido que dice "ejecuta esta función con estos argumentos". La ejecución queda de mi lado. Por eso cada herramienta tiene dos partes: la función de Python que la ejecuta y una descripción que lee el modelo.

Partí con dos herramientas inofensivas, que solo leen:

`tools.py`:

```python
def read_file(path):
    with open(path, encoding="utf-8") as f:
        return f.read()

def current_time():
    return datetime.now().astimezone().isoformat(timespec="seconds")
```

La descripción va en el formato de litellm, que es el de OpenAI: el nombre, para qué sirve y qué argumentos recibe, como un esquema JSON. El modelo solo ve esto, así que la descripción también dice cuándo conviene usarla:

`tools.py`:

```python
{
    "type": "function",
    "function": {
        "name": "read_file",
        "description": "Lee un archivo de texto y devuelve su contenido completo. Úsala cuando la persona pregunte por el contenido de un archivo.",
        "parameters": {
            "type": "object",
            "properties": {
                "path": {
                    "type": "string",
                    "description": "Ruta del archivo, absoluta o relativa a la carpeta donde se ejecuta el agente."
                }
            },
            "required": ["path"]
        }
    }
}
```

Un diccionario, `TOOL_FUNCTIONS`, relaciona cada nombre que conoce el modelo con la función que lo ejecuta.

## El bucle: pedir, ejecutar, devolver

Esta es la pieza central de la versión, y es lo que convierte un chat en un agente. Hasta [v003](https://github.com/Tian-Farias/LearningAgent/tree/main/lagent-v003), cada mensaje de la persona era una llamada al modelo. Ahora puede ser varias: si el modelo pide herramientas, las ejecuto, agrego los resultados a la conversación y lo llamo de nuevo. El bucle termina cuando el modelo responde sin pedir nada.

`agent.py`:

```python
    while True:
        message, usage, _ = send_message(model, system_prompt, messages, tools=TOOL_SCHEMAS)
        calls += 1
        # Una sola llamada sin el dato basta para que la suma deje de ser cierta.
        tokens = getattr(usage, "prompt_tokens", None)
        prompt_tokens = None if prompt_tokens is None or tokens is None else prompt_tokens + tokens

        tool_calls = getattr(message, "tool_calls", None)
        if not tool_calls:
            return message, calls, prompt_tokens
```

Si hay pedidos, guardo primero el mensaje del modelo que los contiene y después un resultado por cada uno. El orden importa: cada resultado lleva el id del pedido al que responde, y la API espera encontrar el pedido antes que sus resultados.

`agent.py`:

```python
        messages.append(assistant_message(message))
        for call in tool_calls:
            print(f"[herramienta: {call.function.name}({call.function.arguments})]")
            result = run_tool(call.function.name, call.function.arguments)
            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": result
                }
            )
```

El bucle vive en su propio archivo para que `main.py` siga siendo el bucle del chat: lee lo que escribe la persona, decide si es un comando y guarda la sesión. Lo que pasa entre la pregunta y la respuesta ahora vive en `agent.py`.

Un turno con herramientas queda así en la memoria:

```text
user: ¿qué dice notas.txt?
assistant: (sin texto) pide read_file({"path": "notas.txt"})
tool: (contenido del archivo)
assistant: El archivo dice...
```

Los pedidos y los resultados se guardan como cualquier otro mensaje, así que en el mensaje siguiente el modelo recuerda lo que leyó. La compactación de [v003](https://github.com/Tian-Farias/LearningAgent/tree/main/lagent-v003) no necesitó cambiar dónde corta: ya cortaba al inicio de un turno, y un pedido y su resultado siempre quedan dentro del mismo turno.

## Los errores de una herramienta son información

El modelo escribe el nombre y los argumentos como un texto JSON, y ese pedido puede venir mal: un archivo que no existe, un argumento con otro formato o una herramienta que no tengo. `run_tool` atrapa esos errores y los devuelve como resultado, en vez de lanzarlos:

`tools.py`:

```python
def run_tool(name, arguments):
    function = TOOL_FUNCTIONS.get(name)
    if function is None:
        return f"Error: no existe la herramienta {name}."
    try:
        # Una herramienta sin argumentos puede llegar con el texto vacío.
        args = json.loads(arguments or "{}")
        if not isinstance(args, dict):
            raise ValueError("los argumentos deben ser un objeto JSON")
        return str(function(**args))
    except Exception as e:
        return f"Error: {type(e).__name__}: {e}"
```

Así el modelo puede corregirse: si el archivo no existe, prueba otra ruta o se lo dice a la persona. Y hay una segunda razón, que terminó siendo la lección del capítulo.

## Lo que aprendí al probarlo

Con el bucle andando, quedaron tres decisiones en el código que tomé "por si acaso". Las revisé con Claude Code, con pruebas contra la API real, para saber cuáles tenían respaldo. Una se confirmó, una se descartó y otra se quedó por coherencia.

**Un pedido sin su resultado rompe la sesión.** En [v003](https://github.com/Tian-Farias/LearningAgent/tree/main/lagent-v003), si la llamada al modelo fallaba, quitaba el mensaje de la persona con `messages.pop()` y listo. Con herramientas, una falla puede llegar a mitad del bucle, cuando ya agregué un pedido y quizás algunos resultados. Si quito solo el último mensaje, la memoria queda con un pedido de herramienta sin su resultado. La prueba lo confirmó: Anthropic rechaza la llamada con este error.

```text
tool_use ids were found without tool_result blocks immediately after
```

Y lo rechaza también cuando después viene una pregunta nueva, porque el pedido huérfano sigue en el historial. La sesión quedaría inutilizable. Por eso `main.py` recuerda dónde empieza el turno y, si algo falla, borra desde ahí:

`main.py`:

```python
            # Posición del mensaje del usuario, que es el último. Se toma después de compactar,
            # porque la compactación borra mensajes del principio y corre las posiciones.
            turn_start = len(messages) - 1
```

```python
            except Exception as e:
                del messages[turn_start:]
```

Se mantiene la regla de los capítulos anteriores: un intercambio fallido no deja rastro, y se puede reintentar sin duplicar la pregunta. Lo mismo pasa con una respuesta final vacía.

**El texto que agregué para "ayudar" confundía al modelo.** Para un archivo vacío, `run_tool` devolvía `"(sin contenido)"`, porque supuse que la API rechazaría un resultado vacío. La prueba mostró lo contrario: la API acepta el resultado vacío y el modelo entiende que el archivo está vacío. Con mi texto, en cambio, el modelo creyó que `(sin contenido)` era lo que decía el archivo. Lo quité. Una protección sin respaldo terminó siendo una fuente de error: conviene probar el supuesto antes de programar alrededor de él.

**Mostrar lo que el modelo dice antes de pedir.** El modelo puede acompañar un pedido con texto, algo como "voy a leer el archivo". Ese texto queda en la memoria y el modelo lo da por dicho, así que lo imprimo en pantalla. Si no, más adelante podría referirse a algo que la persona nunca leyó. En la prueba real el modelo pidió las herramientas sin escribir nada, así que esta decisión no viene de una falla observada. Se queda por coherencia, porque los modelos de Anthropic suelen anunciar lo que van a hacer antes de pedir una herramienta.

## Cuánto cuesta cada mensaje

Cada vuelta del bucle reenvía la conversación completa, con los resultados que se van sumando. Un mensaje que usa una herramienta cuesta al menos dos llamadas, y la segunda lleva el contenido del archivo. Por eso la línea que aparece antes de cada respuesta ahora dice cuántas llamadas hizo el agente y suma los tokens de todas:

```text
[herramienta: read_file({"path": "TODO.md"})]
[llamadas al modelo: 2, mensajes enviados: 3, tokens enviados: 3210]
```

Esta versión todavía no tiene medición en el benchmark. La conversación guionada de los capítulos anteriores mide memoria, y para medir herramientas necesito otro guion.

## Cómo probarlo

Las rutas relativas que pida el modelo se resuelven desde la carpeta donde se ejecuta el agente, así que conviene lanzarlo desde la raíz del repositorio:

```bash
python lagent-v004/main.py pruebas
```

Y pedirle algo que [v003](https://github.com/Tian-Farias/LearningAgent/tree/main/lagent-v003) no podía hacer:

```text
>>> ¿Qué hora es? Y resume en una línea el archivo TODO.md
[herramienta: current_time({})]
[herramienta: read_file({"path": "TODO.md"})]
[llamadas al modelo: 2, mensajes enviados: 8, tokens enviados: T]
Son las ... El archivo TODO.md es la hoja de ruta del proyecto...
```

El texto y los números dependen del modelo. Fíjate en que pidió las dos herramientas en la misma respuesta: el modelo puede pedir varias a la vez, y cada resultado vuelve con el id de su pedido. Con `/memoria` se ven los pedidos y los resultados dentro de la memoria.

## Lo que todavía falta

El agente ejecuta todo lo que el modelo pide, sin ningún límite:

- **Lee cualquier archivo.** `read_file` abre cualquier ruta que pueda leer el usuario que ejecuta el agente, también fuera del proyecto. El modelo decide qué ruta pedir, y un texto que lea puede contener instrucciones que lo lleven a pedir otra.
- **Devuelve resultados de cualquier tamaño.** Un archivo grande entra completo a la conversación, se reenvía en cada vuelta del bucle y puede superar el límite de contexto antes de que la compactación alcance a actuar.
- **El bucle no tiene tope.** Si el modelo pide herramientas una y otra vez, el agente lo sigue llamando, y cada vuelta se cobra. Solo lo detiene `Ctrl+C`.

Con dos herramientas que solo leen el daño es acotado, pero cualquier herramienta nueva heredaría estas tres puertas abiertas. Le di manos a la máquina antes de enseñarle qué no tocar, y ningún tecnosacerdote serio deja así un servidor. Antes de sumar herramientas que escriban o ejecuten comandos hay que poner límites, y eso es lo que hace v005: guardrails.

## El repositorio

{% include embed/github.html repo='Tian-Farias/LearningAgent' description='Construcción de un agente de IA paso a paso' %}

---

> **Serie LearningAgent** · **Arco 2: de chat a agente**, capítulo 1 de 4 \\
> ← **Anterior:** {% include post-link.html slug="learningagent-v003-compactacion-de-memoria" text="v003, resumir antes de olvidar" %} \\
> → **Siguiente:** v005, guardrails (en preparación) \\
> [Repositorio en GitHub](https://github.com/Tian-Farias/LearningAgent)
{: .prompt-info }
