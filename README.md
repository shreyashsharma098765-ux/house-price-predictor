# House Price Prediction Model 🏠

This project is a Machine Learning-based House Price Prediction System that predicts house prices based on various housing features.

The model was trained using housing data and saved using `.pkl` files for future prediction and deployment purposes.

## Project Overview

The project includes:

* Data preprocessing
* Feature scaling
* Model training
* Model evaluation
* Saving trained models using Pickle

The notebook file contains the complete workflow of the project from preprocessing to prediction.

## File Descriptions

* **housepriceprediction.ipynb**
  Jupyter Notebook containing data preprocessing, visualization, model training, evaluation, and prediction code.

* **grid.pkl**
  Stores the trained machine learning model used for house price prediction.

* **scaler.pkl**
  Contains the StandardScaler object used for feature scaling.

* **columns.pkl**
  Stores the feature column names required during prediction.

* **housing.csv**
  Dataset used for training and testing the model.

* **app.py**
  Python file containing prediction-related code and model loading functions.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Pickle

## Features

* House price prediction using Machine Learning
* Data preprocessing and feature scaling
* Trained model saved using `.pkl` files
* Complete workflow available in Jupyter Notebook

## How to Run the Project

1. Install the required libraries:

```bash id="k28v4n"
pip install pandas numpy scikit-learn matplotlib
```

2. Open Jupyter Notebook:

```bash id="c71m9x"
jupyter notebook
```

3. Run the notebook:

```bash id="x63q2z"
housepriceprediction.ipynb
```

## Future Improvements

* Add a frontend UI
* Deploy the model online
* Improve prediction accuracy
* Add advanced visualizations

---

⭐ If you like this project, consider giving it a star on GitHub!
