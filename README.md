# Sentiment Analysis using BERT, RoBERTa, and Phi-2

This project performs sentiment analysis on therapy-related tweets using three transformer-based NLP models: **BERT**, **RoBERTa**, and **Phi-2**. The goal is to classify sentiment (positive, negative, neutral) with improved accuracy through modern language models and advanced preprocessing.

## Overview
- Preprocessing: text cleaning, stopword removal, emoji/hashtag filtering  
- Feature extraction: word cloud, bigram & trigram analysis  
- Oversampling to balance dataset  
- Fine-tuning and evaluation of 3 models  
- Comparative performance analysis

## Models
- **BERT (bert-base-uncased)**
- **RoBERTa (roberta-base)**
- **Phi-2 (fine-tuned, 50 epochs)**

## Results (Summary)
- RoBERTa performed best in overall accuracy  
- BERT strong on neutral sentiment  
- Phi-2 showed balanced performance after fine-tuning

## Project Files
- `sentiment_analysis.ipynb` – Complete implementation  
- `Sentiment_Analysis_with_BERT_RoBERTa_phi2.pdf` – Full project report  

## Technologies
Python, HuggingFace Transformers, Pandas, NumPy, Scikit-Learn, Matplotlib




