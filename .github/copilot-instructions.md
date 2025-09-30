# AI Coding Agent Instructions for PR9 House Price Prediction

## Project Overview
This project focuses on predicting house prices using Scikit-learn. The primary artifact is a Jupyter Notebook (`house_price_pridiction.ipynb`) that contains the data preprocessing, model training, and evaluation workflows.

### Key Components
- **Data Preprocessing**: Includes handling missing values, encoding categorical variables, and feature scaling.
- **Model Training**: Utilizes Scikit-learn models such as linear regression, decision trees, or other regressors.
- **Evaluation**: Metrics like Mean Squared Error (MSE) or R-squared are calculated to assess model performance.

## Developer Workflows

### Running the Notebook
1. Open the `house_price_pridiction.ipynb` file in a Jupyter-compatible environment (e.g., VS Code, JupyterLab).
2. Execute cells sequentially to preprocess data, train models, and evaluate results.

### Adding Dependencies
- Add Python packages directly in the notebook using `!pip install <package>`.
- Ensure all dependencies are listed in the notebook for reproducibility.

### Debugging
- Use print statements or Scikit-learn's built-in methods (e.g., `.get_params()`) to inspect model configurations.
- Visualize data transformations and predictions using libraries like Matplotlib or Seaborn.

## Project-Specific Conventions
- **Notebook Structure**: Each section (e.g., imports, preprocessing, training) should be clearly marked with markdown headers.
- **Code Style**: Follow PEP 8 guidelines for Python code within the notebook.
- **Data Handling**: Use Pandas for data manipulation and ensure all transformations are well-documented.

## Integration Points
- **Scikit-learn**: Core library for machine learning tasks.
- **Pandas**: For data manipulation and preprocessing.
- **Matplotlib/Seaborn**: For data visualization.

## Examples
### Preprocessing Example
```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
data_scaled = scaler.fit_transform(data)
```

### Model Training Example
```python
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)
```

### Evaluation Example
```python
from sklearn.metrics import mean_squared_error
mse = mean_squared_error(y_test, y_pred)
print(f"Mean Squared Error: {mse}")
```

## Key Files
- `house_price_pridiction.ipynb`: The main notebook containing all workflows.

---

For any questions or clarifications, please update this file or add comments in the notebook.