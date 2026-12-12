# Turan-Assistant

**Turan-Assistant** is a Linux-focused terminal AI assistant built to help users handle real tasks efficiently from the command line. It is designed as a practical, tool-using assistant that can support file operations, terminal workflows, system inspection, web access, QR code generation, and lightweight automation.

Turan is not meant to be a generic chat bot. It is built to behave like a direct, capable, and context-aware terminal companion for developers, power users, and Linux enthusiasts.

---

## Features

- **Linux terminal assistant** with a direct, practical interaction style
- **Tool-based workflow** for real task execution instead of fake confirmations
- **File operations**
  - read files
  - create text files
  - update existing files
- **Terminal command execution** through the host shell
- **Web browser launching** from the assistant
- **System awareness**
  - OS detection
  - current directory inspection
  - directory listing
- **QR code generation** in terminal
- **File encryption / decryption utilities**
- **Session memory support** through `memory.txt`
- **Config-driven setup** for easy customization
- **Built for Linux** with terminal-first usage in mind

---

## Why this project exists

Turan-Assistant was created as a practical Linux AI assistant for everyday technical work. The goal is to combine a smart assistant experience with real utility tools so the user can complete tasks faster from the terminal.

Instead of being only a chat interface, Turan is designed to act like a working assistant:
- it can inspect system information,
- interact with files,
- assist with automation,
- and maintain useful context over time.

---

## Requirements

Make sure you have:

- Python 3.10+ recommended
- A Linux system
- A valid Google AI Studio API key
- The required Python packages installed from `requirements.txt`

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Fatih-dev46/Turan-Assistant.git
cd Turan-Assistant
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create your `config.json`

Create a `config.json` file in the project root and add your settings.

> Do **not** commit real API keys or private secrets to GitHub.

Example:

```json
{
  "api_key": "YOUR_GOOGLE_AI_STUDIO_API_KEY",
  "model": "gemini-3.5-flash-lite",
  "system_instruction": "Your system instruction here...",
  "model_memory_file": "memory.txt",
  "key_cryption": "YOUR_ENCRYPTION_KEY"
}
```

---

## Project Structure

```text
Turan-Assistant/
├── main.py
├── config.json
├── memory.txt
├── requirements.txt
└── README.md
```

### File overview

- **`main.py`**  
  Main application file. Starts the assistant and contains the core tool functions.

- **`config.json`**  
  Stores API settings, model selection, system instructions, memory file name, and encryption key.

- **`memory.txt`**  
  Local memory log file used for long-term context storage.

- **`requirements.txt`**  
  Lists the Python dependencies needed to run the project.

- **`README.md`**  
  Project documentation.

---

## Core Capabilities

### File tools
Turan can work with local files in a practical way:
- read existing files
- create new files
- append or update file content

### Terminal tools
Turan can run shell commands through the Linux terminal, which makes it useful for system checks, quick automation, and development tasks.

### Web access
The assistant can open browser links directly when needed.

### QR code generation
Turan can generate QR codes and display them in the terminal.

### Encryption / decryption
The project includes basic file encryption and decryption utilities for supported workflows.

### Memory support
The assistant can store useful long-term context in `memory.txt` to improve future interactions.

---

## Usage

Run the assistant with:

```bash
python3 main.py
```

After launch, interact with Turan in the terminal and ask it to perform supported tasks.

Example use cases:

- check current system information
- inspect a directory
- read or create a text file
- open a website
- generate a QR code
- encrypt or decrypt supported files
- store useful context in memory

---

## Configuration Notes

### `system_instruction`
This project uses a customizable system instruction to shape Turan’s behavior and communication style.

A good system instruction should:
- keep the assistant direct and capable
- preserve a strong terminal-agent personality
- remain professional and practical
- avoid being overly restrictive or overly aggressive
- stay consistent with the project’s Linux-first identity

### `memory.txt`
`memory.txt` is intended for local context storage. On GitHub, it can remain empty by default.

### Security reminder
Never upload real secrets to public repositories:
- API keys
- private tokens
- private encryption keys
- personal credentials

Use placeholders in public repo files.

---

## Roadmap

Possible future improvements:

- richer terminal command handling
- better error recovery
- improved memory management
- command history support
- safer tool permission controls
- more structured logging
- modular tool architecture
- richer Linux system inspection features

---

## Contributing

Contributions are welcome.

If you want to improve the project:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the project
5. Submit a pull request

Please keep the project’s Linux-terminal identity and practical design in mind when contributing.

---

## License

This project is licensed under the **MIT License**.

---

## Developer

Developed by **Fatih**  
GitHub: [Fatih-dev46](https://github.com/Fatih-dev46)

---

## Acknowledgements

Special thanks to everyone who supports open-source development, Linux tools, terminal-based workflows, and practical AI assistants.
