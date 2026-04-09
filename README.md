# Open Cursor AI Stack

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![AI](https://img.shields.io/badge/AI-Powered-purple)
![License](https://img.shields.io/badge/License-MIT-green)

A curated open-source stack for building your own personal AI code assistant. Combines Ollama for local model serving, Continue for VS Code integration, and a local LLM bridge to create a fully self-hosted coding AI -- no cloud API keys required.

---

## Stack Components

1. **Ollama** -- Local model serving and inference
2. **Continue** -- VS Code plugin for AI code assistance
3. **Local-LLM-Bridge** -- Connection layer provided by this repository
4. **Mistral / Llama3** -- Open-source LLM intelligence

---

## Features

- **Fully Local** -- All AI inference runs on your machine with no data leaving your network
- **VS Code Integration** -- Seamless code completion and chat inside your editor
- **Multi-Model Support** -- Switch between Llama3, Mistral, CodeLlama, and other models
- **Custom Tool Configuration** -- Define your own tools and workflows via YAML config
- **Zero API Cost** -- No subscriptions or per-token charges for AI assistance
- **Privacy First** -- Your code never touches external servers

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.9+ | Bridge service runtime |
| Ollama | Local LLM serving |
| Continue (VS Code) | Editor integration |
| YAML | Tool and model configuration |
| Makefile | Build and test automation |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/razinahmed/open-cursor-ai-stack.git
cd open-cursor-ai-stack

# Install Ollama (if not already installed)
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3

# Start the bridge
make build
```

---

## Configuration

Edit `config/tools.yaml` to configure your LLM provider:

```yaml
llms:
  - name: llama3-local
    provider: ollama
    url: http://localhost:11434
```

---

## Project Structure

```
open-cursor-ai-stack/
├── config/
│   └── tools.yaml          # LLM and tool configuration
├── Makefile                # Build and test commands
├── LICENSE                 # MIT License
├── SECURITY.md             # Security policy
└── README.md
```

---

## Usage

```bash
# Build the project
make build

# Run tests
make test
```

---

## Contributing

1. Fork the repository
2. Create a feature branch -- `git checkout -b feature/your-feature`
3. Commit your changes -- `git commit -m "feat: add new feature"`
4. Push and open a Pull Request

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

**Built by [Razin Ahmed](https://github.com/razinahmed)**
