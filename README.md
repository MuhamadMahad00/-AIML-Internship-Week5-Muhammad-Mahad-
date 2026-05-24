# Titanic Survival Prediction - Week 5

This workspace contains a Jupyter notebook that builds and compares classification models for the Titanic survival prediction task. The main notebook is [titanic_classification_week5.ipynb](titanic_classification_week5.ipynb), which walks through data loading, cleaning, feature engineering, model training, evaluation, and visualization.

## Project Files

- [titanic_classification_week5.ipynb](titanic_classification_week5.ipynb) - main analysis notebook
- [train.csv](train.csv) - training dataset used to build the models
- [test.csv](test.csv) - Kaggle test dataset
- [gender_submission.csv](gender_submission.csv) - sample submission format
- [decision_tree_analysis.png](decision_tree_analysis.png) - saved decision tree visualization
- [week5_dashboard.png](week5_dashboard.png) - saved summary dashboard
- [week5_best_model.pkl](week5_best_model.pkl) - serialized best model pipeline

## What The Notebook Covers

The notebook is structured as a full end-to-end classification workflow:

1. Load the Titanic training data from `train.csv`.
2. Clean and prepare the dataset.
3. Engineer features and transform categorical variables.
4. Split the data into training and validation sets.
5. Train and compare multiple classifiers, including:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - K-Nearest Neighbors
6. Evaluate models with metrics and plots such as:
   - classification report
   - confusion matrix
   - ROC curve and AUC
   - feature importance / coefficient analysis
   - threshold analysis
7. Save final artifacts such as plots and the best trained pipeline.

## Requirements

Use an existing Conda environment with the notebook kernel selected in VS Code. The notebook imports the following Python packages:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- joblib

If any of these are missing in your current environment, install them into the same Conda environment before running the notebook.

## How To Run

1. Open [titanic_classification_week5.ipynb](titanic_classification_week5.ipynb) in VS Code.
2. Select your existing Conda kernel, such as the `python_ml` environment already used in this workspace.
3. Run the notebook from top to bottom.
4. Make sure [train.csv](train.csv) stays in the same folder as the notebook, because the notebook loads it with a direct path.

## Expected Outputs

When the notebook runs successfully, it will generate or update the following files in the same folder:

- [decision_tree_analysis.png](decision_tree_analysis.png)
- [week5_dashboard.png](week5_dashboard.png)
- [week5_best_model.pkl](week5_best_model.pkl)

## Notes

- The notebook currently focuses on the Titanic training set and model comparison work.
- The Kaggle test files are included in the folder if you want to extend the notebook to generate a submission file.
- If you move the notebook to a different folder, update the hard-coded data path inside the notebook so it can still find `train.csv`.