# Development Setup

This guide provides detailed instructions for setting up a local development environment to contribute to FileMind.

## Prerequisites

- [Python](https://www.python.org/downloads/) version 3.8 or higher.
- `pip` (Python's package installer), which is usually included with Python.
- [Git](https://git-scm.com/downloads) for version control.

## 1. Fork and Clone

First, create a fork of the main repository on GitHub. Then, clone your fork to your local machine:

```bash
git clone https://github.com/YOUR_USERNAME/filemind.git
cd filemind
```

## 2. Set Up a Virtual Environment

It is highly recommended to work within a Python virtual environment to avoid conflicts with system-wide packages.

```bash
# Create a virtual environment named 'venv'
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS and Linux:
source venv/bin/activate
```

You should see `(venv)` at the beginning of your command prompt, indicating that the virtual environment is active.

## 3. Install Dependencies

FileMind uses `pyproject.toml` to manage its dependencies. To get everything you need for development, including the optional dependencies for the `init` command and development tools, run the following `pip` command from the root of the repository:

```bash
# The '-e' flag installs the project in "editable" mode
pip install -e ".[dev,init]"
```

This command does the following:
- Installs all runtime dependencies (`typer`, `numpy`, etc.).
- Installs all `dev` dependencies (`pytest`, `ruff`, `black`, `pyinstaller`).
- Installs all `init` dependencies (`sentence-transformers`, `optimum`).
- Creates the `filemind` command-line entrypoint linked to your local source code, so any changes you make are immediately reflected.

## 4. Initialize the Application

Before you can run commands like `scan` or `search`, you must first run the `init` command. This downloads the AI model, converts it to ONNX format, and sets up the local database.

*(This step requires an internet connection.)*

```bash
filemind init
```
This will create the application data directory at the standard location for your OS (e.g., `~/.local/share/FileMind` on Linux).

## 5. You're Ready to Code!

You can now run the application locally and start making changes. For example, to test the help output:

```bash
filemind --help
```

To run a scan on a test directory:
```bash
# Create a test directory with some files
mkdir test_docs
echo "hello world" > test_docs/test1.txt

# Run the scan
filemind scan ./test_docs
```

## Code Style & Linting

We use `black` for code formatting and `ruff` for linting. Before committing your code, you can run them to ensure your code adheres to the project's style:

```bash
# Format code with black
black src

# Check for linting issues with ruff
ruff check src
```
