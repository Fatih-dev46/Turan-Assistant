<div align="center">

# Announcement: Turan Assistant for Windows will arrive on December 31st. This time, the program won't be broken.

#  Turan-Assistant

### Intelligent Linux Terminal AI Assistant

<p>
  <img src="https://img.shields.io/github/license/Fatih-dev46/Turan-Assistant?style=for-the-badge" />
  <img src="https://img.shields.io/github/stars/Fatih-dev46/Turan-Assistant?style=for-the-badge" />
  <img src="https://img.shields.io/github/issues/Fatih-dev46/Turan-Assistant?style=for-the-badge" />
  <img src="https://img.shields.io/github/repo-size/Fatih-dev46/Turan-Assistant?style=for-the-badge" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Supported-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20Source-Yes-success?style=for-the-badge" />
</p>

> **A Linux-first terminal AI assistant built for practical work, real tools, and fast execution.**

</div>

---

**Turan-Assistant** is an open-source Linux terminal assistant designed to help users complete everyday technical tasks efficiently from the command line. It combines an AI-driven conversation layer with real utilities such as file operations, terminal commands, browser launching, QR code generation, memory logging, and simple encryption/decryption workflows.

Turan is built to feel like a capable terminal companion rather than a generic chatbot. It is meant for users who prefer direct answers, practical actions, and a clean Linux workflow.

## 🚀 Highlights

- Linux-focused terminal assistant
- AI-powered with configurable model and system instruction
- Tool-based execution instead of pretending actions happened
- File management support
- Terminal command execution
- Browser launching
- QR code generation
- Local memory support via `memory.txt`
- Encryption / decryption utilities
- Config-driven setup
- Open-source and customizable

## 📌 What Turan Can Do

Turan is designed to handle useful terminal and system tasks such as:

- reading files
- creating text files
- appending content to files
- executing shell commands
- opening links in a web browser
- generating QR codes in the terminal
- detecting operating system information
- showing the current working directory
- listing directory contents
- saving useful context into `memory.txt`
- encrypting and decrypting supported files

## 🧠 Project Philosophy

Turan is not just a chat interface.

The goal of this project is to create a terminal assistant that:

- understands user intent,
- uses tools when needed,
- keeps useful context,
- responds clearly and directly,
- and stays practical for Linux users.

The personality is intentionally designed to be confident, technical, and efficient without becoming noisy or overly complicated.

## 🖥️ Requirements

Before running the project, make sure you have:

- Python 3.10+ recommended
- A Linux environment
- A valid Google AI Studio API key
- The required Python packages from `requirements.txt`

## 📦 Installation

### 1) Clone the repository

```bash
git clone https://github.com/Fatih-dev46/Turan-Assistant.git
cd Turan-Assistant
```

### 2) Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies

```bash
pip install -r requirements.txt
```

### 4) Configure the project

Open `config.json` and set your own values for:

- `api_key`
- `model`
- `system_instruction`
- `model_memory_file`
- `key_cryption`

> Do **not** publish real secrets in a public repository.

## ⚙️ Configuration

The project is controlled through `config.json`.

### Example structure

```json
{
  "api_key": "YOUR_GOOGLE_AI_STUDIO_API_KEY",
  "model": "gemini-3.5-flash-lite",
  "system_instruction": "Your custom system instruction here...",
  "model_memory_file": "memory.txt",
  "key_cryption": "YOUR_ENCRYPTION_KEY"
}
```

### `system_instruction`

This value defines how Turan behaves, speaks, and responds.  
You can customize it to make Turan more:

- formal
- direct
- technical
- friendly
- strict
- concise
- Linux-oriented

### `memory.txt`

This file is used to store helpful long-term context.  
On first run, it can be empty and will grow as the assistant learns useful information during use.

## 📁 Project Structure

```text
Turan-Assistant/
├── LICENSE
├── README.md
├── config.json
├── main.py
├── memory.txt
└── requirements.txt
```

### File overview

- **`main.py`** — Main application file. Contains the core assistant logic and tool functions.
- **`config.json`** — Stores API settings, model selection, system instructions, memory file path, and encryption key.
- **`memory.txt`** — Local memory log used for storing useful long-term context.
- **`requirements.txt`** — Lists all external Python dependencies required by the project.
- **`LICENSE`** — Project license file.
- **`README.md`** — Documentation for installation, configuration, and usage.

## 🚀 Usage

After setup, run the assistant with:

```bash
python3 main.py
```

Then interact with Turan from the terminal.

### Example use cases

- check your current directory
- inspect a file
- create a text file
- run a shell command
- open a website
- generate a QR code
- store useful notes into memory
- encrypt or decrypt a supported file

## 🔧 Core Features

### 1. File Tools

Turan can work with files directly from the terminal.  
This includes reading, creating, and updating text-based content.

### 2. Terminal Tools

The assistant can execute shell commands when needed, making it useful for Linux automation and system tasks.

### 3. Browser Support

Turan can open web links automatically when a task requires it.

### 4. QR Code Generation

The project includes terminal-based QR code generation for fast sharing and quick access workflows.

### 5. Memory Support

`memory.txt` is used to keep useful long-term context such as:

- user preferences
- project notes
- recurring tasks
- useful system information
- important development details

### 6. Encryption / Decryption

Turan includes file encryption and decryption utilities for supported workflows.

## 🔐 Security Notes

For safety and good open-source practice:

- never commit real API keys
- never publish private secrets
- keep sensitive values outside public repositories
- use placeholder values in examples
- review your `config.json` before pushing changes

## 🧪 Development Notes

This project is designed to be easy to extend.

Possible future improvements include:

- more advanced tool routing
- better session memory management
- improved error handling
- structured logging
- modular command handling
- additional Linux system utilities
- safer permission checks for privileged actions
- more polished terminal UI behavior

## 🧱 Design Goals

Turan-Assistant focuses on:

- speed
- clarity
- utility
- Linux compatibility
- direct interaction
- practical assistant behavior

The goal is to keep the assistant useful without making it bloated.

## 🤝 Contributing

Contributions are welcome.

If you plan to improve the project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Open a pull request

Please keep the Linux-terminal identity and practical style of the project in mind.

## 📄 License

This project is licensed under the **MIT License**.

## 👤 Author

**Fatih**  
GitHub: [Fatih-dev46](https://github.com/Fatih-dev46)

## 🙌 Acknowledgements

Thanks to everyone who supports open-source development, Linux workflows, and practical AI tools.

<div align="center">

**Made with ❤️ for Linux users and terminal lovers.**

</div>
