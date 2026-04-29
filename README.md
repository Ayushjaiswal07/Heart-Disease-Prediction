# 🫀 Heart Disease Prediction App

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://heart-disease-prediction-5gdpmunkmejg7yhgy2hqw5.streamlit.app/)

A Machine Learning web application built with Streamlit that predicts the likelihood of a patient having heart disease based on various medical attributes. The application uses a K-Nearest Neighbors (KNN) classification model trained on clinical data.

## 🚀 Live Demo
**Access the live web app here:** [Heart Disease Prediction Streamlit App](https://heart-disease-prediction-5gdpmunkmejg7yhgy2hqw5.streamlit.app/)

## ✨ Features
* **User-Friendly Interface**: Built with Streamlit for a clean and interactive UI.
* **Real-time Prediction**: Instantly processes user input to predict the presence of heart disease.
* **Pre-trained ML Model**: Utilizes a highly accurate KNN classifier (`KNN_heart.pkl`).
* **Input Standardization**: Uses a pre-fitted scaler (`scaler.pkl`) to ensure user inputs match the distribution of the training data.

## 🛠️ Tech Stack
* **Frontend/Backend**: Python, [Streamlit](https://streamlit.io/)
* **Machine Learning**: Scikit-Learn (K-Nearest Neighbors)
* **Data Manipulation**: Pandas, NumPy
* **Deployment**: Streamlit Community Cloud

## 📂 Repository Structure

├── app.py                      # Main Streamlit application script
├── heart.csv                   # The dataset used to train and evaluate the model
├── HeartdiseaseFinal.ipynb     # Jupyter Notebook containing EDA, data preprocessing, and model training
├── KNN_heart.pkl               # Saved K-Nearest Neighbors model
├── scaler.pkl                  # Saved standardization scaler for feature scaling
├── columns.pkl                 # Saved list of expected feature columns
├── requirements.txt            # Python dependencies required to run the app
└── Titanic_model.ipynb         # Additional exploratory notebook (Titanic dataset)

## 💻 Local Setup & Installation

To run this project locally on your machine, follow these steps:

**1. Clone the repository**
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

**2. Create a virtual environment (Optional but recommended)**
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

**3. Install dependencies**
pip install -r requirements.txt

**4. Run the Streamlit app**
streamlit run app.py

**5. Open your browser**
Navigate to `http://localhost:8501` to view the app.

## 🧠 Model Details
The underlying model was trained using the `heart.csv` dataset. The training workflow (documented in `HeartdiseaseFinal.ipynb`) involves:
1. **Exploratory Data Analysis (EDA)** to understand feature correlations.
2. **Data Preprocessing**, including handling missing values and feature scaling.
3. **Model Training** using the K-Nearest Neighbors (KNN) algorithm.
4. **Exporting Artifacts** (`KNN_heart.pkl`, `scaler.pkl`, `columns.pkl`) for seamless integration into the Streamlit deployment.

## 📝 Disclaimer
*This application is for educational and demonstrative purposes only. It is not intended to be a substitute for professional medical advice, diagnosis, or treatment.*
