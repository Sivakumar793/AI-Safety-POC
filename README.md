# AI-Safety-POC
A lightweight, CPU-friendly proof-of-concept for enhancing conversational AI safety. Detects abusive language, crisis messages, escalation in conversations, and age-inappropriate content. Built with TF-IDF + Logistic Regression baselines and a FastAPI demo for real-time inference. Easily extensible to Transformer models and production deployment.


# AI Safety Models POC

This repo contains a compact POC demonstrating:
- Abuse Detection
- Crisis Detection (hybrid)
- Escalation Pattern Recognition (rule-based demo)
- Age-based Content Filtering

Run the notebook/script to train baseline models and start a small FastAPI demo.

Requirements: pandas, scikit-learn, fastapi, uvicorn, nltk, joblib

Note: Replace synthetic datasets with public datasets (Jigsaw Toxic Comments, CLPsych, etc.) for production
