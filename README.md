## Global Layoff Intelligence Platform (Notebook Version)

This project is a **single-notebook analytics and machine-learning workspace** built around a real-world layoffs dataset. It lets you **explore global layoffs**, **visualize risk patterns**, and **train a model that predicts layoff risk levels** for new company profiles.

The core of the project is the Jupyter notebook:

- `global_layoff_intelligence.ipynb`
- Data file: `data/layoffs.csv`

There is **no backend or database** in this version – everything runs locally inside the notebook.

---

### 1. Features

- **Data loading & cleaning**
  - Reads `data/layoffs.csv`
  - Cleans dates, percentages, and numeric fields
  - Creates engineered columns like year, month, and `risk_level` buckets

- **Descriptive analytics**
  - KPI dashboard with **Plotly indicator cards** (total layoffs, companies, countries, industries, top country/industry)
  - **Risk distribution donut chart** (Low / Medium / High)
  - **Top countries & industries** by layoffs with labeled bar charts
  - **Time-series trends** of layoffs over time
  - **Funding vs layoffs** scatter / bubble plot

- **Machine learning**
  - Uses **Logistic Regression** and **Random Forest** via `scikit-learn` pipelines
  - Encodes categorical features (`industry`, `country`) with `ColumnTransformer` + `OneHotEncoder`
  - Trains / evaluates classifiers on a `risk_level` target label
  - Shows **classification reports** and a **confusion matrix** for the best model
  - Optionally plots **feature importance** when the best model is a Random Forest

- **Interactive risk prediction**
  - Helper function `predict_risk` that:
    - Accepts `industry`, `country`, and `funds_raised`
    - Returns a predicted risk band (`Low`, `Medium`, `High`) and `P(High)`
  - A styled HTML **“Risk Prediction” card** that displays:
    - Inputs (industry, country, funds raised)
    - Predicted risk with color coding (green / yellow / red)
    - Probability of high risk

---

### 2. Project Structure

- `global_layoff_intelligence.ipynb`  
  Main notebook containing EDA, visualizations, ML training, and prediction utilities.

- `data/layoffs.csv`  
  Input dataset with company-level layoff events (company, industry, country, dates, totals, etc.).

- `requirements.txt`  
  Python package dependencies for running the notebook.

- `docs/`  
  Text documentation for the project:
  - `overview.txt` – high-level description and goals
  - `data_dictionary.txt` – description of key columns in `layoffs.csv`
  - `notebook_guide.txt` – section-by-section tour of the notebook
  - `ml_risk_model.txt` – overview of the risk modeling approach

---

### 3. Getting Started

#### 3.1. Create and activate a virtual environment (recommended)

```bash
cd global-layoff-intelligence-platform
python -m venv .venv
.\.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # macOS / Linux
```

#### 3.2. Install dependencies

```bash
pip install -r requirements.txt
```

#### 3.3. Launch Jupyter and open the notebook

```bash
jupyter notebook
```

Then open `global_layoff_intelligence.ipynb` from the Jupyter UI.

---

### 4. How to Use the Notebook

1. **Run the import/setup cell**  
   - Installs/imports libraries, configures Plotly and Seaborn, and sets a default Plotly template.

2. **Load and clean data**  
   - Executes the data loading / cleaning section that builds the main `df` DataFrame used everywhere else.

3. **Explore KPIs and charts**  
   - Run the KPI indicator cell and visualization cells to see:
     - Key metrics at a glance
     - Risk distribution donut chart
     - Top countries / industries bar charts
     - Time-series plots and funding vs layoffs relationships

4. **Train the ML models**  
   - Run the model-building section:
     - Splits data into train/test
     - Builds pipelines for Logistic Regression and Random Forest
     - Trains both models and prints classification reports
     - Picks the **best model** based on accuracy

5. **Inspect model performance**  
   - Run the confusion matrix cell to see how the best model performs across `Low`, `Medium`, and `High` risk classes.
   - If the best model is Random Forest, you can also run the feature-importance cell to understand the most important features.

6. **Try the risk prediction card**  
   - Run the prediction helper and the styled HTML card cell.
   - By default it uses:
     - The most common industry and country in the dataset
     - A median-like `funds_raised` value
   - You can modify these inputs directly in the cell to simulate different company profiles.

---

### 5. Extending the Project

Some ideas to extend this notebook:

- Add new **segments** (e.g., by region, company size) and visualize them.
- Experiment with additional **ML models** (e.g., Gradient Boosting, XGBoost, calibrated models).
- Add simple **what-if scenarios** (sliders for funding, sliders for macroeconomic conditions, etc.).
- Export results as static **reports** (e.g., HTML or PDF via nbconvert).

---

### 6. Suggested Repository Names

If you publish this on GitHub, here are some name ideas:

- `global-layoff-intelligence-notebook`
- `layoff-risk-analytics`
- `global-layoff-insights-ml`
- `layoff-intelligence-lab`
- `workforce-layoff-risk-dashboard`

Pick the one that best matches how you want others to perceive the project (more “analytics” vs more “ML” vs more “dashboard”).
