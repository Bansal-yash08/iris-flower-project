# Iris Flower Classification Project

This project uses the Iris flower dataset to classify flower species from sepal and petal measurements. It includes data inspection, visualization, preprocessing, model training, and evaluation.

## Files

- `iris_flower_project.ipynb` - Jupyter notebook for the complete classification workflow.
- `iris.csv` - Iris dataset used in the notebook.
- `requirements.txt` - Python packages used in the project.

## Dataset Columns

The dataset contains `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, and `species`.

## How To Run

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Open `iris_flower_project.ipynb` in Jupyter Notebook, JupyterLab, Google Colab, or VS Code.
3. If running locally, update any `/content/iris.csv` path in the notebook to `iris.csv`.
4. Run the notebook cells from top to bottom.

## Project Highlights

- Performs exploratory data analysis on Iris measurements.
- Checks missing values, unique values, and summary statistics.
- Visualizes feature relationships.
- Splits data into training and testing sets.
- Trains machine learning classifiers such as Logistic Regression, KNN, Decision Tree, Random Forest, SVM, and Naive Bayes.
