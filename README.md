# RL Labs Tasks 🧠

Simple setup for running the Frozen Lake notebook. Follow the steps below and you’ll be up and learning fast.

## 📁 What’s inside
- `RL LAB'S TASK'S/FROZEN_LAKE.ipynb` — Frozen Lake notebook (Gymnasium/Gym style)
- `test.py` — tiny sanity-check script

---

## 🚦 Quickstart (8 steps)

🧱 Step 1: Create a virtual environment
- Windows (PowerShell):
```powershell
python -m venv venv
```
- macOS / Linux:
```bash
python3 -m venv venv
```

🚀 Step 2: Activate the environment
- Windows (PowerShell):
```powershell
./venv/Scripts/Activate.ps1
```
- Windows (Command Prompt):
```bat
venv\Scripts\activate
```
- macOS / Linux:
```bash
source venv/bin/activate
```

📦 Step 3: Upgrade pip (recommended)
```bash
pip install --upgrade pip
```

🧩 Step 4: Install Gymnasium and Pygame
```bash
pip install "gymnasium[box2d]" pygame
```
Note: Frozen Lake itself doesn’t need Box2D, but this makes it easier to try more environments later.

🧠 Step 5: Verify the setup
Run the small check script:
```bash
python test.py
```

🧪 Step 6: Install Jupyter
```bash
pip install jupyter
```

⚙️ Step 7: Register your environment as a Jupyter kernel
```bash
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

📓 Step 8: Launch notebooks
```bash
python -m jupyter notebook
```
Then open: `RL LAB'S TASK'S/FROZEN_LAKE.ipynb`

---

## 🛠️ Troubleshooting
- PowerShell execution policy (if activation is blocked):
	```powershell
	Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
	./venv/Scripts/Activate.ps1
	```
- Make sure you select the "Python (venv)" kernel in Jupyter/VS Code.
- If Box2D wheels fail on your platform, you can skip it for Frozen Lake:
	```bash
	pip install gymnasium pygame
	```

---

Made with ❤️ by @zaid783
