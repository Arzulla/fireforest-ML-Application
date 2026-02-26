🔥 FWI Prediction Web App (Flask + Machine Learning)

This project is a Flask-based Machine Learning web application that predicts the Fire Weather Index (FWI) using a trained Ridge Regression model.

The user provides meteorological inputs through a web interface, and the model returns the predicted FWI value.

🚀 Features

🌡 Predicts Fire Weather Index (FWI)

📊 Ridge Regression model

📏 StandardScaler for feature scaling

🌐 Simple and clean Flask web interface

🧠 Pre-trained ML model loaded with Pickle

🧮 Input Features

The model takes the following parameters:

Temperature

RH (Relative Humidity)

Ws (Wind Speed)

Rain

FFMC

DMC

ISI

Classes

Region

🏗 Tech Stack

Python

Flask

Scikit-learn

Pandas

NumPy

Pickle

📂 Project Structure
├── models/
│   ├── ridge.pkl
│   └── scaler.pkl
├── templates/
│   ├── index.html
│   └── home.html
├── app.py
└── README.md
⚙️ Installation & Setup

Clone the repository:

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

Create virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

Install dependencies:

pip install -r requirements.txt

Run the application:

python app.py

App will run at:

http://localhost:5001
🧠 How It Works

User enters meteorological data.

Data is scaled using StandardScaler.

Ridge Regression model predicts FWI.

Result is displayed on the web page.

📌 Future Improvements

Add model comparison (Linear, Lasso, Random Forest)

Improve UI design

Add input validation

Deploy to cloud (Render / AWS / Railway)
