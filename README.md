# Mental Health Text Classifier

Machine learning model for classifying mental health conditions from text data.

## Description

This project implements a text classification system that identifies mental health patterns in written statements. The model uses TF-IDF vectorization and Logistic Regression to classify text into seven mental health categories.

## Features

- Text-based mental health classification
- Support for 7 categories: Anxiety, Depression, Stress, Normal, Bipolar, Suicidal, Personality Disorder
- Confidence scoring for predictions
- Interactive prediction function
- Data visualization and model evaluation metrics

## Dataset

- Source: Kaggle Sentiment Analysis for Mental Health
- Total samples: 52,681
- Training set: 42,144 samples (80%)
- Test set: 10,537 samples (20%)

## Model Performance

- Algorithm: Logistic Regression
- Vectorization: TF-IDF (5000 features, unigrams and bigrams)
- Accuracy: 75-85%

## Requirements
```
scikit-learn>=1.0.0
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
```

## Installation

Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/mental-health-ai-classifier.git
cd mental-health-ai-classifier
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the notebook in Google Colab or Jupyter Notebook.

Example prediction:
```python
text = "I feel anxious and cannot sleep"
prediction, confidence, probabilities = predict_mental_health(text)
print(f"Prediction: {prediction}")
print(f"Confidence: {confidence:.1f}%")
```

## Project Structure
```
mental-health-ai-classifier/
├── Mental_Health_AI_Saumya.ipynb
├── requirements.txt
└── README.md
```

## Results

The model achieves 75-85% accuracy across all categories with detailed performance metrics available in the notebook including precision, recall, F1 scores, and confusion matrix.

## Disclaimer

This project is for educational and research purposes only. It is not intended for medical diagnosis or treatment. 

## License

MIT License

## Author

Saumya Neupane

## Acknowledgments

- Dataset: Kaggle Sentiment Analysis for Mental Health
- Framework: scikit-learn