# GuideMe AI v0.1
Windows desktop prototype (Python 3.10+). Uses Tkinter for a lightweight UI and Ollama for vision inference.

## Setup
1. Install Python from https://www.python.org/downloads/ (include Windows launcher and Tcl/Tk).
2. Use the existing Ollama server at http://10.10.10.66:8085. No local Ollama installation is required on the client.
3. On the Ollama server, if needed, run `ollama pull qwen2.5vl:7b` (several GB; sufficient RAM required). If you already have a compatible vision model, use that instead. A smaller alternative is `ollama pull gemma3:4b`.
4. Extract the entire ZIP and double-click setup.bat. Then double-click start.bat.
5. Keep the remote Ollama server running and ensure the client can reach it. Default URL: http://10.10.10.66:8085. Click Load models and choose your installed vision model.

## Usage
Open the application you want help with. Click Capture screen; GuideMe hides for two seconds. Switch to the target window if necessary. Review the screenshot, type a question, click Ask AI and confirm the destination. Read the guidance. Capture again for the next step.

## Limitations and privacy
Captures the first physical monitor only, not continuous video. No automatic clicks, highlights, voice, RAG or agentic execution. Screenshots are held in memory and sent to the configured Ollama endpoint only after confirmation. A remote endpoint receives your image; use only a trusted endpoint for privacy; the configured LAN URL uses unencrypted HTTP. Do not capture passwords, personal records or employer-confidential screens. AI may be wrong. No screenshots or chats are intentionally saved to disk by this app. Ollama and OS behavior are separate. Model weights and Python are not bundled. Model availability and speed depend on your Ollama version and hardware. This is source code, not a compiled EXE. Syntax checked; Windows GUI and live model inference have not been tested in the build environment.

## Troubleshooting
- Connection refused: start Ollama, check URL and try Load models.
- Model not found: run ollama list and select an installed vision model.
- Slow or out of memory: try a smaller vision model.
- Capture wrong window: switch to target during the two-second delay; use the first monitor.
- Dependency error: rerun setup.bat with internet access.
