# Intellecta

Intellecta is a desktop learning management and time management app powered by a locally run LLM. It is built with Electron (Node.js) for the app and a Python FastAPI backend for the AI features, and was developed primarily with reasoning models in mind.

Features:
- Courses and learning materials with a built-in editor
- Calendar and schedule management
- AI assistant running a local GGUF model through llama.cpp (llama-cpp-python)
- Session-based RAG: answers grounded in your uploaded files, indexed with FAISS
- Schedule-aware assistant mode that uses your upcoming events to help plan your time
- Speech input through Whisper speech-to-text

---

Requirements
```
Node.js
npm
Anaconda
```

---

## Getting Started

### app setup

Navigate to the `app/` directory and run:

```
cd app
npm install
npm start
```

### Python setup
Navigate to the `python/` directory and run :
```
cd python
conda env create -f environment.yml
conda activate IntellPython
python main.py
```

---
### LLM Model

The python uses `Llama.cpp` to run the model so only use model with `.gguf` extension. To load a model, in the folder adjacent to the `main.py` create a `models` folder and place the `.gguf` model in that folder.
During the first launch the python server will create a `config.json` where you can adjust the file name of the model accordingly in that file later.
```
Intellecta/
├── app/
│ ├── . . .
└── python/
| ├── models/
| | └── DeepseekR1.gguf
| ├── environment.yml
| ├── config.json
| └── main.py
```
The model used during development is taken from [Hugging Face](https://huggingface.co/DevQuasar/deepseek-ai.DeepSeek-R1-Distill-Qwen-7B-GGUF)
