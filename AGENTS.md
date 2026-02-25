# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

AIOS (LLM Agent Operating System) is a Python research project that embeds LLMs into an OS-like architecture for scheduling and managing multiple LLM-powered agents concurrently. It is a single Python CLI application (no web server, no Docker, no database).

### Python Version

Python 3.11 is required. The project pins `torch==2.0.1` which does not support Python 3.12+.

### Virtual Environment

The venv is at `/workspace/.venv`. Always activate it before running commands:
```bash
source /workspace/.venv/bin/activate
```

### OpenAGI Companion Package

The AIOS codebase imports from `openagi.src.agents.*`, which comes from the [OpenAGI](https://github.com/agiresearch/OpenAGI) repository cloned at `/workspace/OpenAGI`. The repo is pinned to commit `65ed2ff` (before the tool-calling refactor that changed the `AgentProcess` API from `prompt` to `message`). A `.pth` file adds it to the Python path automatically within the venv.

**Important:** Later versions of OpenAGI renamed the package to `pyopenagi` and restructured the module layout, breaking compatibility with AIOS. Do not update the OpenAGI checkout.

### Additional Dependencies Beyond requirements.txt

The OpenAGI agents import packages not listed in AIOS's `requirements.txt`:
- `chromadb`, `llama-index-core==0.10.43`, `llama-index-embeddings-huggingface==0.2.2`, `llama-index-vector-stores-chroma==0.1.10` (for RAGAgent)
- `arxiv` (for AcademicAgent)
- `diffusers==0.27.2` (for CreationAgent)
- `sentence-transformers==2.7.0` (for llama-index embeddings)
- `huggingface-hub==0.22.2` (compatible with diffusers 0.27.2 and torch 2.0.1)
- `httpx<0.28` (compatible with openai==1.20.0; newer httpx removed the `proxies` kwarg)

### Running Tests

```bash
source /workspace/.venv/bin/activate
pytest -s tests/test_lru_k_replacer.py tests/test_memory.py -v
```

- `test_lru_k_replacer.py` and `test_memory.py` run without API keys
- `test_llms.py` requires a Gemini API key (`GEMINI_API_KEY`)
- `test_tools.py` has a broken import (`src.tools` was moved to OpenAGI) and cannot be collected
- `test_remove` in `test_lru_k_replacer.py` has a pre-existing failure (expects ValueError that isn't raised)

### Running the Application

The app requires at least one LLM API key. Set keys in `.env` or environment:
```bash
export OPENAI_API_KEY=<your-key>
python main.py --llm_name gpt-3.5-turbo
```

See `scripts/run/`, `scripts/interactive/`, `scripts/eval/` for example run scripts. Refer to README.md section 3.2 for all modes (demonstration, interactive, evaluation).

### Pre-commit / Linting

Pre-commit hooks are configured (`.pre-commit-config.yaml`): trailing whitespace, end-of-file fix, YAML check, and safety dependency scan. The safety check will always report vulnerabilities due to pinned old package versions -- this is expected.
