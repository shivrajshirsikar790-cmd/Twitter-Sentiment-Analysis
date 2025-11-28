# Twitter Sentiment Analysis

A Natural Language Processing project that analyzes sentiment in Twitter data using NLTK VADER.

## Overview
This project performs sentiment analysis on text data, classifying tweets as Positive, Negative, or Neutral using the VADER (Valence Aware Dictionary and sEntiment Reasoner) sentiment analyzer.

## Features
- Text preprocessing and cleaning
- Sentiment classification (Positive/Negative/Neutral)
- Compound sentiment scores
- Visualization of sentiment distribution

## Technologies Used
- Python
- NLTK (Natural Language Toolkit)
- VADER Sentiment Analyzer
- Pandas
- Matplotlib

## How It Works
1. Input text data is preprocessed
2. VADER analyzer computes sentiment scores
3. Compound score determines final sentiment classification
4. Results are visualized and displayed

## Sentiment Classification
- Positive: compound score >= 0.05
- Negative: compound score <= -0.05
- Neutral: -0.05 < compound score < 0.05

## How to Run
1. Open the notebook in Google Colab
2. Run all cells sequentially
3. Enter text to analyze sentiment

## Author
Created for Codec Technologies Internship

## Colab Notebook
[Open in Google Colab](https://colab.research.google.com/drive/1XIU9U_DXg0vwy5_PFZl9vEiC2z54vwOa)
