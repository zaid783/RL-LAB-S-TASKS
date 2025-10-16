# Reinforcement Learning Labs

A starter repository for Reinforcement Learning projects, featuring an interactive Frozen Lake environment built with Gymnasium and OpenAI Gym standards.

## Contents

- `FROZEN_LAKE.ipynb` — Interactive Frozen Lake notebook demonstrating RL concepts with Gymnasium

---

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Virtual environment support (built-in to Python)

### Installation Steps

#### Step 1: Create a Virtual Environment

**Windows:**
```powershell
python -m venv venv
```

**macOS / Linux:**
```bash
python3 -m venv venv
```

#### Step 2: Activate the Virtual Environment

**Windows (PowerShell):**
```powershell
./venv/Scripts/Activate.ps1
```

**Windows (Command Prompt):**
```bat
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

#### Step 3: Upgrade pip

```bash
pip install --upgrade pip
```

#### Step 4: Install Dependencies

Install Gymnasium with Box2D support and Pygame:

```bash
pip install Box2D
pip install gymnasium
pip install pygame
```

#### Step 5: Verify Installation

Run the test script to ensure everything is configured correctly:

```bash
python test.py
```

#### Step 6: Install Jupyter and IPython Kernel

```bash
pip install jupyter ipykernel
```

#### Step 7: Register the Virtual Environment with Jupyter

```bash
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

#### Step 8: Launch Jupyter Notebook

Run Jupyter from the same terminal to use the active virtual environment:

```bash
python -m jupyter notebook
```

Then open: `RL LABS TASKS/FROZEN_LAKE.ipynb`

---

## Troubleshooting

**PowerShell Execution Policy Error**

If PowerShell blocks script execution, run the following command in the same terminal before activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
./venv/Scripts/Activate.ps1
```

**Jupyter Kernel Selection**

In VS Code or Jupyter, ensure you have selected the "Python (venv)" kernel from the kernel selector to use the correct environment.

**Box2D Installation Issues**

If you encounter errors installing box2d-py, use the pre-built binary version:

```bash
pip install --only-binary :all: box2d-py
```

Alternatively, for Frozen Lake (which does not require Box2D), install Gymnasium without the extra:

```bash
pip install gymnasium pygame
```

---

## Project Structure

```
.
├── venv/                      # Virtual environment directory
├── FROZEN_LAKE.ipynb          # Main Frozen Lake notebook
├── test.py                    # This test file
└── README.md                  # Installation verification script     

```

---

## Usage

1. Ensure your virtual environment is activated
2. Launch Jupyter: `python -m jupyter notebook`
3. Select the "Python (venv)" kernel
4. Open and run `FROZEN_LAKE.ipynb`

---

## Technologies Used

- **Gymnasium** — Modern RL environment library
- **OpenAI Gym** — Standard RL interface
- **Pygame** — Visualization and rendering
- **Jupyter Notebook** — Interactive computing environment
- **Python 3.8+** — Programming language

---

## Notes

- Always activate the virtual environment before running any scripts
- The virtual environment isolates project dependencies from system Python
- Jupyter must be launched from the terminal with the active virtual environment for proper kernel configuration