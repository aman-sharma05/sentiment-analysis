
# Sentiment Analysis of Reviews

This project is a simple web application that performs sentiment analysis on customer reviews using a Naive Bayes classifier. It is trained on a dataset of Amazon product reviews from Kaggle and uses a Streamlit web interface for real-time prediction.

---

## 📌 Features

- Binary Sentiment Analysis (Positive / Negative)
- Text preprocessing using NLTK
- Machine learning model: Naive Bayes
- TF-IDF Vectorization
- Web interface with Streamlit
- Real-time prediction from user input

---

## 🗂 Project Structure

```
sentiment_app/
├── app.py                # Streamlit interface
├── train_model.py        # Model training and saving
├── model.pkl             # Trained model
├── vectorizer.pkl        # Trained TF-IDF vectorizer
├── 1429_1.csv            # Amazon Reviews dataset
├── requirements.txt      # Project dependencies
└── README.md             # This file
```

---

## ⚙️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/aman-sharma05/sentiment-analysis.git
cd sentiment_app
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Train the model (optional if `.pkl` files are missing)

```bash
python train_model.py
```

### 4. Launch the app

```bash
streamlit run app.py
```

---

## 📊 Dataset

- **Name**: Amazon Reviews Dataset
- **Source**: [Kaggle - 1429_1.csv](https://www.kaggle.com/datasets/datafiniti/consumer-reviews-of-amazon-products)

---

## 🛠 Libraries Used

- `pandas`
- `nltk`
- `scikit-learn`
- `streamlit`
- `joblib`

---

## 📷 App Preview

> You can input your review and get instant sentiment prediction via the browser.

---

## 🙋‍♂️ Author

**Aman Kumar Sharma**  
📧 sharmaaman9837@gmail.com  
📍 Moradabad, India  

---

## 📄 License

This project is free to use for learning, research, and personal development purposes.
