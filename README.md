# Benchmark-Aligned Multi-Dataset Email Classification and Automated Email Draft Generation

This project presents a benchmark-aligned email intelligence system that combines machine learning–based email classification with automated response draft generation. Multiple classical machine learning models, including Multinomial Naive Bayes, Complement Naive Bayes, Logistic Regression, LinearSVC, and a Dummy baseline, are evaluated using TF-IDF features across Business Email Intent, Enron Spam, and SpamAssassin datasets.

The project follows a reproducible machine learning workflow consisting of dataset auditing, preprocessing, feature extraction, cross-validation, locked test evaluation, model comparison, and diagnostic visualizations. Based on the predicted email intent, the system also generates structured professional email reply drafts while maintaining an auditable inference pipeline.

The implementation is developed in Python using Scikit-learn, TensorFlow, Pandas, Matplotlib, and Sentence Transformers, providing a complete end-to-end framework for email classification, benchmarking, and intelligent draft generation.