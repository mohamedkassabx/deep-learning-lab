# Bank Customer Churn Prediction

A Neural Network project built with PyTorch to predict whether a bank customer is likely to churn.

## Dataset

The project uses the [Bank Customer Churn Dataset](https://www.kaggle.com/datasets/santoshd3/bank-customers) from Kaggle.

## Project Workflow

- Exploratory Data Analysis (EDA)
- Feature and Target Separation
- Train / Validation / Test Split
- Categorical Encoding and Feature Scaling
- PyTorch Tensors, Datasets and DataLoaders
- Neural Network Development
- Model Training with Early Stopping
- Class Imbalance Handling
- Threshold Tuning
- Model Evaluation
- Model and Preprocessor Saving
- New Customer Prediction
- Gradio Interface

## Model

Neural Network architecture:

```text
13 → 64 → 32 → 1
```

The model uses:

- ReLU activation
- BCEWithLogitsLoss
- Adam optimizer
- Early Stopping
- Class weighting for imbalanced data

## Results

Final test results:

| Metric | Score |
|---|---:|
| Accuracy | 84.95% |
| Precision | 63.38% |
| Recall | 61.67% |
| F1 Score | 62.52% |
| Test Loss | 0.7273 |

## Gradio Interface

The project includes a Gradio interface where users can enter customer information and receive:

- Churn probability
- Churn prediction

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Gradio
- Joblib

## Project Structure

```text
bank-customer-churn-prediction/
│
├── bank_customer_churn_prediction.ipynb
├── churn_model.pth
├── preprocessor.pkl
└── README.md
```

## Future Improvements

- Feature Engineering
- Model Deployment
- Further model optimization

## Conclusion

This project demonstrates an end-to-end Machine Learning workflow using PyTorch, from data preprocessing and model training to evaluation, saving, inference, and a user-facing Gradio interface.