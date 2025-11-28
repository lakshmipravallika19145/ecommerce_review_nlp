# E-commerce Review NLP System

A machine learning-powered sentiment analysis system for e-commerce product reviews. This application uses Natural Language Processing (NLP) to analyze customer reviews, extract key features, and predict sentiment to provide actionable insights.

## 🚀 Features

- **Sentiment Analysis**: Classifies reviews as positive, negative, or neutral
- **Feature Extraction**: Automatically extracts important features from review text
- **TF-IDF Vectorization**: Converts text data into numerical features for model training
- **Web Interface**: User-friendly dashboard for review analysis
- **Model Evaluation**: Comprehensive performance metrics and evaluation tools
- **Real-time Predictions**: Instant sentiment prediction on new reviews

## 🛠️ Tech Stack

- **Programming Language**: Python
- **Machine Learning**: Scikit-learn, TensorFlow
- **NLP**: TF-IDF, Text Preprocessing
- **Web Framework**: Flask
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn

## 📁 Project Structure

```
ecommerce_review_nlp/
│
├── data/
│   └── suggestions_from_test.json    # Sample predictions and suggestions
│
├── models/
│   ├── sentiment_model.pkl           # Trained sentiment classification model
│   ├── sentiment_model.pk1           # Model backup
│   ├── tfidf_vectorizer.pkl          # TF-IDF vectorizer
│   └── tfidf_vectorizer.pk1          # Vectorizer backup
│
├── src/
│   ├── evaluate_model.py             # Model evaluation scripts
│   ├── extract_issues.py             # Extract issues from reviews
│   ├── feature_extraction.py         # Feature engineering module
│   ├── predict.py                    # Prediction pipeline
│   ├── preprocess.py                 # Text preprocessing utilities
│   ├── train_model.py                # Model training script
│   └── train_sentiment_model.py      # Sentiment model training
│
├── templates/
│   └── (HTML templates for web interface)
│
├── app.py                            # Flask application
├── column.py                         # Column definitions
├── requirements.txt                  # Project dependencies
├── test.py                           # Testing script
├── train.py                          # Main training pipeline
└── README.md                         # Project documentation
```

## 🔧 Installation

1. **Clone the repository**
```bash
git clone https://github.com/lakshmipravallika19145/ecommerce_review_nlp.git
cd ecommerce_review_nlp
```

2. **Create virtual environment** (recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Training the Model

```bash
# Train the sentiment analysis model
python train.py

# Or train specific components
python src/train_sentiment_model.py
```

### Running the Web Application

```bash
# Start the Flask server
python app.py
```

Visit `http://localhost:5000` in your browser to access the web interface.

### Making Predictions

```bash
# Run predictions on new data
python src/predict.py
```

### Model Evaluation

```bash
# Evaluate model performance
python src/evaluate_model.py
```

## 📊 Model Performance

- **Algorithm**: Machine Learning classification (details in training scripts)
- **Vectorization**: TF-IDF (Term Frequency-Inverse Document Frequency)
- **Features**: Extracted using custom feature engineering pipeline
- **Metrics**: Accuracy, Precision, Recall, F1-Score

## 🎯 Use Cases

- **Product Development**: Identify common issues and feature requests
- **Customer Service**: Prioritize negative reviews for quick response
- **Marketing Insights**: Understand customer sentiment trends
- **Quality Assurance**: Monitor product quality through review analysis

## 🔮 Future Enhancements

- [ ] Add support for multiple languages
- [ ] Implement deep learning models (LSTM, BERT)
- [ ] Real-time dashboard with analytics
- [ ] Integration with e-commerce APIs
- [ ] Aspect-based sentiment analysis
- [ ] Review summarization feature

## 📝 Requirements

```
Python >= 3.8
Flask
Scikit-learn
TensorFlow
Pandas
NumPy
Matplotlib
Seaborn
NLTK / spaCy (for text preprocessing)
```

See `requirements.txt` for complete dependencies.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Lakshmi Pravallika**
- GitHub: [@lakshmipravallika19145](https://github.com/lakshmipravallika19145)

## 🙏 Acknowledgments

- Thanks to the open-source community for amazing libraries
- Inspired by real-world e-commerce review analysis needs
- Built with passion for NLP and customer insights

---

⭐ If you find this project useful, please consider giving it a star!
