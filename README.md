# Local Agent Orchestrator

> Orquestación de agentes de IA locales, sin depender de la nube: privacidad y coste cero como punto de partida.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/downloads/)

## Estado actual

Prototipo en desarrollo. Hoy funciona la base del orquestador:

- Carga la configuración de agentes y modelo desde `config/config.yaml`.
- Registra los agentes activados en la configuración (`web_researcher`, `code_analyzer`, `text_summarizer`, `document_reader`).
- Asigna cada tarea al agente pedido por nombre o por especialidad (por ejemplo, `python` va a `code_analyzer`).
- Ejecuta una demostración con cuatro tareas de ejemplo y registra la actividad en `logs/orchestrator.log`.

Todavía no hace, y no queremos aparentarlo:

- No llama aún a Ollama ni a ningún modelo: la respuesta de cada agente es simulada.
- Los paquetes `src/agents/` y `src/orchestrator/` están vacíos, a la espera de la implementación de cada agente.
- No hay Docker ni pruebas automatizadas por ahora.

## Puesta en marcha

Requisitos: Python 3.10 o superior.

```bash
git clone https://github.com/netmarti/local-agent-orchestrator.git
cd local-agent-orchestrator
pip install -r requirements.txt
python src/main.py
```

La demostración asigna cada tarea a su agente y muestra el resultado por consola. La carpeta `logs/` se crea sola si no existe.

Ollama será necesario cuando los agentes llamen de verdad a un modelo local; la configuración ya prevé el modelo (`llama3` por defecto en `config/config.yaml`).

## Estructura

```text
local-agent-orchestrator/
├── src/
│   ├── main.py          # Orquestador y demostración
│   ├── utils.py         # Utilidades (simulación y chequeo de Ollama)
│   ├── agents/          # Agentes especializados (pendiente)
│   └── orchestrator/    # Lógica del orquestador (pendiente)
├── config/
│   └── config.yaml      # Modelo, agentes y parámetros
└── requirements.txt
```

## Cómo funciona

1. El orquestador lee `config/config.yaml` y activa los agentes marcados como `enabled`.
2. Cada tarea puede pedir un agente por nombre (`code_analyzer`) o una especialidad (`python`); si no hay coincidencia, se asigna al primer agente disponible.
3. El agente devuelve su respuesta (hoy simulada) y todo queda registrado en el log.

## Siguientes pasos

- Conectar con Ollama para respuestas reales de un modelo local.
- Implementar los agentes especializados en `src/agents/`.
- Añadir pruebas automatizadas de la asignación de tareas.

## Licencia

MIT. Ver [LICENSE](LICENSE).

Hecho por Daniel (netmarti) para la comunidad de IA local.
