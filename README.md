# INVERSE

**Open Agent Hackathon 2026 · Reasoning Architecture track**

INVERSE is a collaborative multi-agent system that explores how a small team can use local models to investigate questions, perform calculations, and review answers with evidence. The project aims to make agent work inspectable through citations, traces, and replayable missions.

## Architecture

Atlas plans a mission and assigns tasks to specialist agents. The agents use tools and exchange messages; Vera reviews their results before Atlas assembles an answer. Shared memory, mission records, and a Streamlit interface make the process available for inspection.

| Agent | Responsibility |
| --- | --- |
| Atlas | Plans tasks and assembles answers. |
| Scout and Euler | Retrieve cited data and perform checked calculations. |
| Ada | Works through multi-step problems with tools. |
| Vera | Reviews results and sends weak work back for revision. |
| Warden | Starts standing and queued missions. |
| Sentinel and Forge | Review code and design new agents. |
| Tinker | Works on code changes in a sandbox subject to the project's gates. |

The implementation uses Python, Streamlit, NVIDIA Nemotron, Meterless Nightshift and Ollama, with Zetaris and Meterless services. The [original README](https://github.com/mathib2/inverse#readme) explains the components and setup.

## Demonstrations and limitations

The public repository includes [saved mission evidence](https://github.com/mathib2/inverse/tree/main/docs/evidence/missions) that can be replayed in the interface, plus a [demo script](https://github.com/mathib2/inverse/blob/main/docs/hackathon/DEMO_SCRIPT.md). The project documents limitations and [benchmark results](https://github.com/mathib2/inverse/blob/main/docs/BENCH.md); its headline eight-task result has a documented qualification under strict review. No individual performance or contribution is claimed here.

## Team and source

The submission notes list Mathias Benitez, Agustin Benitez, Stephen Zook, Angel Gonzalez, and Santiago Carbajal. Individual contributions are not specified here.

[Original INVERSE repository](https://github.com/mathib2/inverse) · [Submission notes](https://github.com/mathib2/inverse/blob/main/docs/hackathon/SUBMISSION.md)

