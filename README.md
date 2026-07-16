# Docu
This repository contains the official documentation for the QuadFlyController project, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

Hola

Live Documentation: [quadflycontroller.github.io/Docu](https://quadflycontroller.github.io/Docu/)

## Instructions to clone

Run the next command:
```
git clone git@github.com:QuadFlyController/Docu.git
```

## Building Documentation Locally

Follow these steps to build and preview the documentation locally before pushing changes.

### Prerequisites

- **Python 3.8+** - [Download Python](https://www.python.org/downloads/)
- **pip** (usually comes with Python)

Verify your installations:
```bash
python --version
pip --version
```

### Setup Instructions

#### 1. Create a Virtual Environment
This isolates the project dependencies and prevents conflicts with other Python projects.

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows (CMD):**
```cmd
python -m venv venv
venv\Scripts\activate
```

**On Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

You'll know the virtual environment is active when you see `(venv)` at the beginning of your terminal prompt.

#### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

#### 3. Build and Serve the Documentation
```bash
mkdocs serve
```

This will:
- Build the documentation
- Start a local development server
- Watch for changes and automatically rebuild

Open your browser and navigate to: **http://127.0.0.1:8000**

The documentation will automatically reload when you make changes to the markdown files.

### Clean Up
To deactivate the virtual environment when you're done:
```bash
deactivate
```

To remove the virtual environment entirely (recreate it if needed):
```bash
# macOS/Linux
rm -rf venv

# Windows
rmdir /s venv
```

## License
This project is licensed under the MIT License.
