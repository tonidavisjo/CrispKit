<div align="center">
  <img src="crispkitlogo.png" alt="CrispKit Logo" width="400"/>
</div>

# CrispKit

**Developed by Toni Davis Jo**

A professional Python toolkit for data science projects following the CRISP-DM (Cross-Industry Standard Process for Data Mining) methodology. CrispKit provides a structured, reproducible workflow for executing data science experiments from business understanding through deployment.

---

## 🚀 How to Run This Project

### Prerequisites

- **Python 3.13 or higher**
- **UV package manager** (modern Python dependency management tool)

### Step 1: Install UV Package Manager

First, install UV on your system:

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Alternative:** Visit the UV documentation for other installation methods.

### Step 2: Clone or Download This Repository

```bash
# Clone the repository
git clone <repository-url>
cd crispkit

# Or download and extract the ZIP file, then navigate to the folder
```

### Step 3: Set Up the Virtual Environment

Create an isolated Python environment for this project:

```bash
uv venv
```

This creates a `.venv` folder containing your project's Python environment.

### Step 4: Activate the Virtual Environment

Activate the environment based on your operating system:

**macOS/Linux:**
```bash
source .venv/bin/activate
```

**Windows (Command Prompt):**
```cmd
.venv\Scripts\activate.bat
```

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**Windows (Git Bash):**
```bash
source .venv/Scripts/activate
```

You should see `(.venv)` appear in your terminal prompt, indicating the environment is active.

### Step 5: Install Project Dependencies

Install all required Python packages:

```bash
uv sync
```

This installs:
- **Jupyter** - For interactive notebooks
- **Pandas** - For data manipulation
- **Matplotlib** - For data visualization

### Step 6: Launch Jupyter Notebook

Start the Jupyter notebook server:

```bash
jupyter notebook
```

This will:
1. Start a local server
2. Open your default web browser
3. Display the project file structure

### Step 7: Start Your Data Science Project

Navigate to the `docs/` folder in Jupyter and open the notebooks in order:

1. **1. Business Understanding.ipynb** - Define your project objectives
2. **2. Data understanding.ipynb** - Explore and analyze your data
3. **3. Data preparation.ipynb** - Clean and transform your data
4. **4. Modeling.ipynb** - Build and train your models
5. **5. Evaluation.ipynb** - Assess model performance
6. **6. Deployment.ipynb** - Plan and execute deployment

### Step 8: Add Your Data

Place your datasets in the appropriate folders:

- `data/raw/` - Your original, unmodified datasets
- `data/interim/` - Transformed data during processing
- `data/final/` - Final processed datasets ready for modeling

---

## 📁 Project Structure

```text
crispkit/
│
├── data/                           # Data storage
│   ├── raw/                       # Original datasets (never modify)
│   ├── interim/                   # Intermediate transformations
│   └── final/                     # Final processed datasets
│
├── docs/                           # CRISP-DM workflow notebooks
│   ├── 1. Business Understanding.ipynb
│   ├── 2. Data understanding.ipynb
│   ├── 3. Data preparation.ipynb
│   ├── 4. Modeling.ipynb
│   ├── 5. Evaluation.ipynb
│   └── 6. Deployment.ipynb
│
├── .venv/                          # Virtual environment (created by you)
├── pyproject.toml                  # Project configuration
├── uv.lock                         # Dependency lock file
└── README.md                       # This file
```

---

## 🔄 The CRISP-DM Workflow

This template implements the industry-standard CRISP-DM methodology:

### Phase 1: Business Understanding
Define project objectives, success criteria, and translate business goals into data science problems.

### Phase 2: Data Understanding
Collect initial data, explore its properties, identify quality issues, and form initial hypotheses.

### Phase 3: Data Preparation
Select, clean, transform, and construct the final dataset for modeling.

### Phase 4: Modeling
Select modeling techniques, design tests, build models, and tune parameters.

### Phase 5: Evaluation
Assess models against business objectives, review the process, and determine next steps.

### Phase 6: Deployment
Plan deployment, establish monitoring, produce final reports, and document learnings.

---

## 💡 Tips for Using This Template

### Working with Notebooks

- **Run cells sequentially** - Execute cells in order from top to bottom
- **Document as you go** - Add markdown cells to explain your thinking
- **Save frequently** - Use `Ctrl+S` (or `Cmd+S` on Mac) to save your work
- **Restart kernel if needed** - Use "Kernel > Restart & Clear Output" for a fresh start

### Managing Data

- **Never modify raw data** - Keep original files in `data/raw/` unchanged
- **Use interim for experiments** - Save intermediate transformations in `data/interim/`
- **Final data for modeling** - Only put production-ready datasets in `data/final/`

### Best Practices

- **Version control** - Use Git to track changes to your notebooks and code
- **Clear outputs before committing** - Use "Cell > All Output > Clear" before Git commits
- **Add a .gitignore for data** - Don't commit large datasets to Git
- **Document decisions** - Explain why you made specific choices in your analysis

---

## 🛠️ Customization

### Adding More Python Packages

To add additional packages to your project:

```bash
# Add a package
uv add package-name

# Example: Add scikit-learn
uv add scikit-learn
```

### Creating Additional Folders

Common additions to the project structure:

```bash
mkdir src          # For reusable Python modules
mkdir models       # For saved model files
mkdir reports      # For generated reports and visualizations
mkdir notebooks    # For exploratory analysis
```

### Using Different Python Versions

To use a specific Python version:

```bash
uv venv --python 3.11  # Use Python 3.11
uv venv --python 3.12  # Use Python 3.12
```

---

## 🔧 Troubleshooting

### Virtual Environment Not Activating

If activation fails, try:
- Ensure you're in the project directory
- Check that `.venv` folder exists
- Try using the full path to the activation script

### Jupyter Not Found

If `jupyter notebook` command fails:
```bash
# Ensure environment is activated, then reinstall
uv sync --force
```

### Package Installation Issues

If `uv sync` fails:
```bash
# Try removing the lock file and reinstalling
rm uv.lock
uv sync
```

---

## 📚 About CRISP-DM

CRISP-DM (Cross-Industry Standard Process for Data Mining) is a proven methodology for data science projects. It provides:

- **Structured approach** - Clear phases and deliverables
- **Iterative process** - Flexibility to revisit earlier phases
- **Industry-standard** - Widely adopted across organizations
- **Business-focused** - Aligns technical work with business goals

---

## 👨‍💻 About the Developer

**CrispKit** was developed by **Toni Davis Jo** to provide the data science community with a practical, production-ready implementation of the CRISP-DM methodology.

---

## 📖 Additional Resources

- CRISP-DM Reference Guide
- Data Science Best Practices (neptune.ai)
- UV Package Manager Documentation
- Jupyter Notebook Documentation

---

## ☕ Support & Premium Content

If you found **CrispKit** helpful, you might find even more valuable premium resources and advanced data science content on my Buy Me a Coffee page!

[![Buy Me a Coffee](buymeacoffee.png)](https://buymeacoffee.com/tonidavisjo)

**[Visit my Buy Me a Coffee page](https://buymeacoffee.com/tonidavisjo)** for:
- Premium data science templates
- Advanced CRISP-DM workflows
- Exclusive tutorials and guides
- One-on-one consulting
- And much more!

Your support helps me create more free and premium content for the data science community. Thank you! 🙏

