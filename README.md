# 📈 Stock Forecasting Web App

An interactive **Streamlit Dashboard** for stock price analysis and forecasting.  
It uses **5 years of historical stock data** and provides **visualizations, error metrics, and predictive insights** using machine learning models.

---

## 🚀 Features
- 📊 **Data Exploration** – Explore stock dataset (`all_stocks_5yr.csv`)  
- 🔍 **Company Filtering** – Select specific stocks for analysis  
- 🧮 **Model Comparison** – Compare ARIMA, LSTM, Prophet, or baseline models  
- 📉 **Error Metrics** – MSE, RMSE, and MAE shown in interactive charts  
- 📅 **Forecasting** – Predict future stock movements  
- 📺 **Streamlit Dashboard** – Easy-to-use interactive web app  

---

## 📊 Dataset

This project uses the **All Stocks 5-Year dataset** from Kaggle:  
[🔗 Kaggle Dataset Link](https://www.kaggle.com/datasets/rohitjain454/all-stocks-5yr)  

Since the file is large, it is hosted on **Google Drive** for direct access:  
[📂 Google Drive Dataset Link](https://drive.google.com/file/d/1RnAnC6hzF7pPynaRmnGRQ5aqP-EQhhBe/view?usp=sharing)  

---

## 🌐 Deployment

The app is designed to be deployed on **Streamlit Cloud** for public access.  
It automatically fetches the dataset from Google Drive, so no manual upload is required.  

---

## 📦 Requirements

streamlit
pandas
numpy
matplotlib
scikit-learn
prophet
gdown