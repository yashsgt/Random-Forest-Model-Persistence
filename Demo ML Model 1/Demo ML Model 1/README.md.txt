# Random Forest Regressor: Model Persistence Using Pickle

### Training, Saving and Reusing Machine Learning Models with Python

## Project Overview

Machine Learning development does not end with training a model. Saving and reusing trained models is an essential part of building practical and reusable Machine Learning applications.

In this project, I implemented a Random Forest Regressor using Python and Scikit-learn and explored model persistence using Python's Pickle module.

The project demonstrates how to serialize a trained Machine Learning model, save it as a `.pkl` file, and deserialize it whenever required without training the model again.

## Objectives

- Implement a Random Forest Regressor using Scikit-learn.
- Understand the working of Random Forest Regression.
- Configure and train a model with 100 decision trees.
- Work with 13 input features.
- Save the trained model using Python's Pickle module.
- Load the previously saved model.
- Understand model serialization and deserialization.
- Explore how trained Machine Learning models can be reused.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Scikit-learn | Machine Learning model implementation |
| Pickle | Model serialization and deserialization |
| Jupyter Notebook | Interactive development environment |

## Model Implementation

### 1. Random Forest Regressor

Implemented the Random Forest Regressor using Scikit-learn.

**Model Configuration:**
- Algorithm: Random Forest Regressor
- Number of Estimators: 100
- Input Features: 13
- Base Estimator: Decision Tree Regressor

### 2. Model Serialization

Serialization is the process of converting a trained Python object into a format that can be stored and reused later.

Used the Pickle module to save the trained model as `model.pkl`.

```python
import pickle

with open('model.pkl', 'wb') as file:
    pickle.dump(model, file)
```

### 3. Model Deserialization

Deserialization is the process of loading a previously saved Python object back into memory.

Used `pickle.load()` to retrieve the trained model.

```python
with open('model.pkl', 'rb') as file:
    new_model = pickle.load(file)
```

### 4. Model Verification

Successfully loaded the saved model into `new_model` and verified that it was a RandomForestRegressor with its fitted attributes.

## Key Learning Outcomes

- Understanding Random Forest Regression.
- Working with Scikit-learn estimators.
- Saving trained Machine Learning models.
- Understanding Pickle serialization and deserialization.
- Reusing trained models without retraining.
- Understanding the importance of model persistence in Machine Learning workflows.

## Future Scope

- Use the saved model for making predictions on new data.
- Build a simple web application using Flask or Streamlit.
- Explore model deployment techniques.
- Compare Pickle with Joblib for model persistence.
- Integrate the model into a complete Machine Learning application.

## Important Note

Only load Pickle files from trusted sources, as loading untrusted Pickle files can execute malicious code.

---

## Author

**Yash Singh**

Computer Science Engineering | Data Science