<picture>
  <source media="(prefers-color-scheme: dark)" srcset="contour/dark.svg">
  <img alt="Sentinel — Offline incident analysis" src="contour/light.svg" width="100%">
</picture>

# Sentinel

An offline investigation prototype that turns local system events into a timeline. Sentinel uses a local language model to explain the sequence without sending the logs to a hosted AI service.

## How the prototype works

1. **Collect evidence.** Read locally collected records of sign-ins, process activity and system events.
2. **Build a timeline.** Correlate related events and put them in chronological order.
3. **Explain the sequence.** A local Gemma model receives structured evidence and drafts a plain-language account for review.

## Project design

| Layer | Technologies described in the design |
| --- | --- |
| Analysis and API | Python · FastAPI |
| Local inference | Ollama · Gemma 4 E4B |
| Storage and display | SQLite · React |

[Original project brief, architecture and installation notes](PROJECT.md)

This repository contains the project description. The prototype is intended for investigation and analysis. Verify model explanations against the underlying records. The repository includes no executable or installable source.
