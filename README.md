This project predicts the emotional tone of a given text using Natural Language Processing (NLP). It uses the SentenceTransformer model (all-MiniLM-L6-v2) to generate embeddings and a GRU-based deep learning model to classify emotions such as happiness, sadness, fatigue, and others.

Project Overview

Tech Stack
Python
Flask (Web Framework)
Keras (Deep Learning)
SentenceTransformer (all-MiniLM-L6-v2)
HTML and CSS for frontend interface
Google Colab for model training

Objective

To develop a web-based NLP model that can classify text into multiple emotion categories using embeddings and deep learning techniques.

Model Development (Google Colab)

The dataset (text.csv) was imported and explored using pandas and seaborn.

Text data was embedded into a 384-dimensional feature vector using SentenceTransformer('all-MiniLM-L6-v2').

Labels were encoded using LabelEncoder and converted into categorical form.

A GRU-based Sequential model was built with the following structure:

Input Layer (384 features)

GRU Layer

Dropout Layer (for regularization)

Dense Layer with softmax activation (for classification)

The model was compiled using the Adam optimizer and trained on the embeddings.

After training, the final model was saved as a .keras file and used in the Flask web application for live predictions.

Emotion Categories
Emotion Label	Description
Neutral / Mixed feelings	Balanced or unclear emotion
Mild positive / reflective emotion	Slight happiness or reflection
Romantic / affectionate feeling	Love, care, affection
Confident / content / expressive	Self-assured or satisfied tone
Sadness / depression / helplessness	Negative or sad tone
Fatigue / exhaustion / burnout	Tired or drained emotion
Web Application Overview

The Flask application loads the trained GRU model (model_fixed (1).keras) and the SentenceTransformer encoder.

The user enters text in a form through the web interface.

The text is encoded using the same transformer model and passed to the GRU for emotion prediction.

The app displays:

Predicted emotion label

Confidence percentage

Probability distribution for all emotion categories

Project Structure
Emotion-Prediction-NLP/
│
├── app.py                  # Flask backend
├── model_fixed (1).keras   # Trained GRU model
├── static/
│   └── style.css           # Frontend styling
├── templates/
│   └── index.html          # HTML page
├── final_nlp_project.ipynb # Model training notebook
├── README.md               # Project documentation
└── requirements.txt        # Dependencies

Setup Instructions

Clone this repository

git clone https://github.com/<your-username>/Emotion-Prediction-NLP.git
cd Emotion-Prediction-NLP


Create a virtual environment and activate it

python -m venv venv
venv\Scripts\activate   # for Windows
# or
source venv/bin/activate  # for macOS/Linux


Install dependencies

pip install -r requirements.txt


If you do not have a requirements.txt file, create one with the following content:

Flask
sentence-transformers
tensorflow
keras
numpy
pandas


Run the Flask application

python app.py


Open your browser and go to
http://127.0.0.1:5000/
