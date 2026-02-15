# Sports vs Politics Text Classifier

Binary text classification project comparing machine learning algorithms for categorizing news articles as sports or politics.

## Overview

This project implements custom feature extraction methods and compares three classification algorithms on a balanced dataset of 800 samples.

## Files

- `create_dataset.py` - Generates the dataset
- `feature_extraction.py` - Custom implementation of BoW, TF-IDF, and bigrams
- `classifier_comparison.py` - Runs experiments and compares classifiers
- `visualize_results.py` - Creates performance graphs
- `demo.py` - Interactive testing
- `analyze_dataset.py` - Dataset statistics

## Setup

```bash
pip install -r requirements.txt
```

## Usage

```bash
python classifier_comparison.py

python visualize_results.py


python demo.py
```

## Results

| Feature | Classifier | Accuracy |
|---------|-----------|----------|
| Bag of Words | Naive Bayes | 86.25% |
| TF-IDF | Naive Bayes | 85.00% |
| Bigrams | Naive Bayes | 85.00% |

## Implementation

**Feature Extraction:** Built from scratch without using sklearn's CountVectorizer or TfidfVectorizer

**Classifiers:** sklearn (Naive Bayes, Decision Tree, Random Forest)

**Dataset:** 800 samples (400 sports, 400 politics) with 20% ambiguous cases

## Author

B23CM1014
