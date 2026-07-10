## AI Finance Manager – Environment Setup

### 1. Prerequisites
- **Python**: 3.9+ installed and added to PATH  
- **Git** (optional but recommended)

### 2. Clone or Open the Project
If using Git:
```bash
git clone <your-repo-url> AI_Finance_Manager
cd AI_Finance_Manager
```
If not using Git, just make sure all project files (including `app.py`) are in the `AI_Finance_Manager` folder.

### 3. Create and Activate Virtual Environment (Recommended)
From the project root (`AI_Finance_Manager`):

```bash
python -m venv venv
```

Activate it on **Windows (PowerShell)**:
```bash
.\venv\Scripts\Activate.ps1
```

On **Windows (cmd)**:
```bash
venv\Scripts\activate.bat
```

On **macOS / Linux**:
```bash
source venv/bin/activate
```

### 4. Install Dependencies
With the virtual environment active, run:
```bash
pip install -r requirements.txt
```

This installs **Flask** (and any other packages you add later).

### 5. Database Setup
Make sure your database initialization script (for example `database_setup.py`) has been run so that:
- **Database file** (e.g. `finance.db` or `database/finance.db`) exists
- **Users table** and any income/expenses tables are created

Typical usage (adjust file name/path to match your setup):
```bash
python database_setup.py
```

### 6. Run the Flask App
From the project root, with the virtual environment active:

```bash
python app.py
```

By default, Flask will run at:
- `http://127.0.0.1:5000/`

Open this URL in your browser to see:
- Login / register pages
- Dashboard and other routes as you build them

### 7. Common Commands Cheat Sheet
- **Activate venv (PowerShell)**: `.\venv\Scripts\Activate.ps1`
- **Install dependencies**: `pip install -r requirements.txt`
- **Run database setup**: `python database_setup.py`
- **Run app**: `python app.py`

Once you follow these steps, you have a full **working environment setup** for `AI_Finance_Manager` that you can reuse every day (Day 3, 4, 5, etc.).


"# AI-Finance-Manager" 
