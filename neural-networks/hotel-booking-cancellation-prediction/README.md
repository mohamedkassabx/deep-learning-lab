# Hotel Booking Cancellation Prediction

A Neural Network project built with PyTorch to predict whether a hotel booking is likely to be canceled.

## Dataset

The project uses the [Hotel Booking Demand Dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) from Kaggle.

## Project Workflow

- Exploratory Data Analysis (EDA)
- Data Cleaning and Duplicate Removal
- Feature and Target Separation
- Train / Validation / Test Split
- Missing Values Handling
- Categorical Encoding and Feature Scaling
- PyTorch Tensors, Datasets and DataLoaders
- Neural Network Development
- Model Training with Early Stopping
- Learning Rate Scheduling
- Threshold Tuning
- Model Evaluation
- Model and Preprocessor Saving
- New Booking Prediction

## Model

Neural Network architecture:

```text
27 → 128 → 64 → 1
```

The model uses:

- ReLU activation
- Dropout (0.2)
- BCEWithLogitsLoss
- Adam optimizer
- Early Stopping
- ReduceLROnPlateau Scheduler

## Results

Final test results using a threshold of `0.35`:

| Metric | Score |
|---|---:|
| Accuracy | 82.91% |
| Precision | 66.72% |
| Recall | 75.46% |
| F1 Score | 70.82% |
| ROC-AUC | 0.9013 |
| PR-AUC | 0.7864 |

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Joblib

## Project Structure

```text
hotel-booking-cancellation-prediction/
│
├── hotel_booking_cancellation_prediction.ipynb
├── artifacts/
│   ├── hotel_model.pth
│   └── preprocessor.pkl
└── README.md
```

## Future Improvements

- Feature Engineering
- Model Deployment using FastAPI
- Probability Calibration
- Further Model Optimization

## Conclusion

This project demonstrates an end-to-end Deep Learning workflow using PyTorch, from data preprocessing and neural network training to model evaluation, threshold tuning, saving, and making predictions on new bookings.