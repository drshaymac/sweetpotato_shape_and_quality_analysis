# sweetpotato_shape_quality_2026
# Project Title (Paper Name)
Brief project description here.

## Project Structure
project/
    Paper1_code_2026.ipynb
    Paper1_functions_2026.ipynb
    data/
        data.csv
    .gitignore
    README.md

## Setup Instructions
### 1. Clone the Repository
```bash
git clone https://github.com/drshaymac/sweetpotato_shape_quality_2026.git
cd your-repo
```

### 2. Create Virtual Environment
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install pandas numpy seaborn matplotlib scipy ydata-profiling scikit-learn statsmodels joblib ipykernel
```

### 4. Register Jupyter Kernel
```bash
python -m ipykernel install --user --name=.venv --display-name "Project Env"
```

### 5. Add Data
Place your `data.csv` file in the `data/` folder.

## Running the Notebook
- Open `notebook1.ipynb` in VSCode
- Select `.venv` as the kernel
- Run all cells

## Notes
- Data is private and not included in this repository
- Notebook is compatible with both local VSCode and Google Colab environments
- When returning to the project, activate the virtual environment first:
```bash
source .venv/bin/activate
```
