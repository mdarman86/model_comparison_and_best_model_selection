# Model Comparison & Best Model Selection

## Objective
Compare multiple machine learning classification models and select the best-performing model based on evaluation metrics.

## Dataset
Breast Cancer Dataset (Scikit-learn built-in dataset)

## Tools & Libraries
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Joblib

## Steps Performed
1. Loaded dataset and prepared features and target.
2. Split data into train and test sets (same split for all models).
3. Applied feature scaling using StandardScaler.
4. Trained multiple models:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM)
5. Evaluated each model using:
   - Accuracy
   - Precision
   - Recall
   - F1-Score
6. Stored results in a comparison table.
7. Plotted bar chart to compare model performance.
8. Selected the best model based on test accuracy.
9. Saved the best model as `best_model.pkl`.

## Deliverables
- Model comparison table
- Performance comparison plot
- Best saved model file (`best_model.pkl`)

## Conclusion
Multiple models were trained and evaluated on the same dataset. Based on performance metrics, the best-performing model was selected and saved. This task demonstrates practical model comparison and selection similar to real-world machine learning workflows.
