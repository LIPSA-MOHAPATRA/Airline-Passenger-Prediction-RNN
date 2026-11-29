# ✈️ Airline Passenger Prediction Using RNN and LSTM

## 📌 Project Overview
This project focuses on predicting monthly airline passenger numbers using Deep Learning techniques. It compares Vanilla RNN, LSTM, and a Baseline model to evaluate their forecasting performance.

## 🎯 Objectives
- Analyze historical airline passenger data.
- Apply time-series preprocessing.
- Build and train RNN and LSTM models.
- Compare model performance using evaluation metrics.

## 📊 Dataset
- **Dataset:** Airline Passengers
- **Source:** [Airline Passengers Dataset](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv)
- **Records:** 144 monthly observations.
- **Period:** 1949–1960.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow / Keras
- Scikit-learn

## 🧠 Models Implemented
1. Baseline Model
2. Vanilla Recurrent Neural Network (RNN)
3. Long Short-Term Memory (LSTM)

## 📈 Model Performance

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Baseline | 46.36 | 53.72 | 10.08% |
| Vanilla RNN | 36.28 | 43.46 | 7.51% |
| LSTM | 270.89 | 280.06 | 57.81% |

**Best Performing Model:** Vanilla RNN.

## 📂 Project Files
- `RNN PROJECT.PY` – Complete project implementation.
- `vanilla_rnn_model.keras` – Saved RNN model.
- `lstm_model.keras` – Saved LSTM model.

## 🚀 Conclusion
The project demonstrates the use of deep learning for time-series forecasting. Among the tested models, Vanilla RNN achieved the best prediction performance.

## 👩‍💻 Author
Created as a Deep Learning project for learning and practical implementation.
