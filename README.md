# Data Science Pipeline Project

A complete machine learning pipeline for predicting customer product recommendations based on review data.

## Overview

This project builds an end-to-end machine learning pipeline that processes customer review data to predict whether a customer will recommend a product. The pipeline handles numerical, categorical, and text data through proper preprocessing and feature engineering.

## Dataset

The dataset contains customer reviews with the following features:
- **Numerical**: Age, Positive Feedback Count
- **Categorical**: Division Name, Department Name, Class Name  
- **Text**: Review Title, Review Text
- **Target**: Recommended IND (0=No, 1=Yes)

## Pipeline Components

### 1. Data Preprocessing
- **Numerical features**: StandardScaler normalization
- **Categorical features**: OneHotEncoder for dummy variables
- **Text features**: TfidfVectorizer for text-to-numbers conversion
- **Missing values**: SimpleImputer for robust handling

### 2. Feature Engineering
- TF-IDF vectorization for text analysis
- Enhanced NLP features:
  - Sentiment analysis (Spacy)
  - Text length metrics
  - Keyword scoring

### 3. Model Training
- RandomForest classifier as base model
- Pipeline integration for seamless preprocessing + prediction
- Cross-validation for robust evaluation

### 4. Hyperparameter Tuning
- Grid Search for systematic parameter optimization
- 5-fold cross-validation
- Performance comparison across multiple configurations

## Key Results

- **Original RandomForest**: 87.5% test accuracy
- **Enhanced NLP Model**: 84.8% test accuracy  
- **Tuned Model**: Optimized through grid search

## Usage

1. Load the dataset: `data/reviews.csv`
2. Run the Jupyter notebook: `data-science-pipeline.ipynb`
3. The pipeline will automatically:
   - Preprocess all data types
   - Train the model
   - Generate predictions
   - Evaluate performance

## Requirements

- pandas
- scikit-learn
- matplotlib
- seaborn
- spacy
- numpy

## Project Structure

```
├── data/
│   └── reviews.csv
├── data-science-pipeline.ipynb
└── README.md
```

## Features

✅ Complete preprocessing pipeline  
✅ Multiple data type handling  
✅ NLP feature engineering  
✅ Hyperparameter optimization  
✅ Performance evaluation  
✅ Cross-validation  

This pipeline demonstrates best practices for production-ready machine learning workflows.