# Rock vs Mine Prediction

## Overview
This project implements a machine learning model to predict whether an object detected by sonar is a rock (R) or a mine (M) using logistic regression. The model is trained on sonar data and achieves high accuracy in classification.

## Dataset
The project uses the Sonar Dataset, which contains 208 samples with 60 features each representing sonar signal frequencies. The target variable indicates whether the object is a Mine (M) or Rock (R).

- **Source**: UCI Machine Learning Repository (Sonar Dataset)
- **Features**: 60 numerical features (sonar signal frequencies)
- **Target**: Binary classification (M for Mine, R for Rock)
- **Samples**: 208 instances

## Technologies Used
- **Python**: Programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning library
  - LogisticRegression for model training
  - train_test_split for data splitting
  - accuracy_score for model evaluation

## Installation and Requirements
1. Ensure Python 3.x is installed
2. Install required packages:
   ```bash
   pip install numpy pandas scikit-learn
   ```
3. Place the `sonar_dataset.csv` file in the project directory

## Usage
1. Open the `Rock_vs_Mine_Prediction.ipynb` notebook in Jupyter Notebook or JupyterLab
2. Run the cells in order to:
   - Import dependencies
   - Load and explore the dataset
   - Preprocess the data
   - Train the logistic regression model
   - Evaluate model performance

## Model Performance
The logistic regression model is trained on 90% of the data and tested on 10%. The training accuracy is calculated to assess model performance.

## Project Structure
```
├── README.md
├── Rock_vs_Mine_Prediction.ipynb
└── sonar_dataset.csv (not included - download from UCI repository)
```

## Future Improvements
- Try other classification algorithms (SVM, Random Forest, Neural Networks)
- Perform hyperparameter tuning
- Add feature selection techniques
- Implement cross-validation for more robust evaluation

## Author
Kshitij

## License
This project is for educational purposes.