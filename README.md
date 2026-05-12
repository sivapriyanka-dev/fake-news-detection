# 📰 Fake News Detection

A Natural Language Processing (NLP) project that classifies news articles as **FAKE** or **REAL** using **TF-IDF Vectorization** and **Logistic Regression**.

---

## 📌 Project Overview

This project uses machine learning and NLP techniques to detect whether a news article is fake or genuine.

The workflow includes:

- Loading and merging real/fake news datasets
- Data preprocessing
- Text cleaning
- Feature engineering
- TF-IDF vectorization
- Logistic Regression model training
- Performance evaluation
- Custom prediction function

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- WordCloud

---

## 📂 Dataset

Dataset contains:

- Fake news articles
- Real news articles

Source: Kaggle Fake and Real News Dataset

---

## 📊 Exploratory Data Analysis

Performed:

- Fake vs Real distribution analysis
- Text preprocessing
- Word cloud generation

### Fake vs Real Distribution

![Distribution](screenshots/fake_vs_real_distribution.png)

---

### Fake News Word Cloud

![Fake WordCloud](screenshots/fake_wordcloud.png)

---

### Real News Word Cloud

![Real WordCloud](screenshots/real_wordcloud.png)

---

## ⚙️ Model Training

Model used:

**Logistic Regression**

Text vectorization:

**TF-IDF Vectorizer**

Train/Test split:

- 80% Training
- 20% Testing

---

## 📈 Results

Accuracy achieved:

**98%**

### Confusion Matrix

![Confusion Matrix](screenshots/confusion_matrix.png)

Classification performance:

- Precision: 98–99%
- Recall: 98–99%
- F1 Score: 98%

---

## 🚀 Custom Prediction

Example:

```python
predict_news("Breaking news about election fraud...")
```

Output:

```text
🚨 Fake News
```

---

## Installation

```bash
git clone https://github.com/YOUR-USERNAME/fake-news-detection.git
cd fake-news-detection
pip install -r requirements.txt
jupyter lab
```

---

## Future Improvements

- Deploy with Streamlit
- Try Naive Bayes / Random Forest
- Use advanced NLP models (BERT)

---

## 👩‍💻 Author

**Siva Priyanka M**

- GitHub: https://github.com/sivapriyanka-dev
- LinkedIn: YOUR_LINKEDIN_URL

Passionate about Machine Learning, NLP, and building real-world AI projects 🚀
