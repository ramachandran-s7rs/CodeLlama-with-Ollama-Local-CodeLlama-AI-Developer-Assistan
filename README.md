# CodeLlama-with-Ollama-Local-CodeLlama-AI-Developer-Assistan
Offline-capable coding assistant powered by CodeLlama via Ollama and Streamlit for Python code generation, explanation, debugging, and optimization.


# Local CodeLlama AI Developer Assistant

Local developer assistant powered by **CodeLlama** via **Ollama** and **LangChain**, supporting code generation, explanation, debugging, and optimization without sending source code to external APIs.

## Capabilities & Prompt Templates
- **Generate Code:** Produces typed, documented Python solutions with edge-case handling and usage examples.
- **Explain Code:** Breaks down control flow, data structures, and time/space complexity.
- **Debug Code:** Diagnoses tracebacks and logic flaws, then supplies corrected implementations.
- **Optimize Code:** Recommends readability, memory, and algorithmic improvements with trade-offs.

## Project Structure
```text
.
├── codellama_assistant.py   # Task prompts, ChatOllama/Ollama loader, and task helpers
└── app.py                   # Streamlit UI with task selector, editor, and model controls
