Medical ChatBot

Disclaimer: This chatbot is for educational purposes only and is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a licensed healthcare provider for any health concerns. If you are experiencing a medical emergency, please seek immediate medical attention.

📌 Project Overview

This project demonstrates how to build a medical chatbot using Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and fine-tuning techniques.

The chatbot helps users by suggesting possible conditions based on symptom inputs, while reinforcing that its outputs are not medical diagnoses.

The work is structured in multiple milestones, beginning from rule-based approaches and gradually evolving to embedding-based retrieval and fine-tuned LLMs.

🚀 Features

Data Preprocessing: Transform raw disease-symptom datasets into clean, model-ready format.

Rule-Based Chatbot (TF-IDF + Cosine Similarity): A baseline system for matching symptoms to diseases.

RAG + Embeddings: Uses SentenceTransformers with Llama-2 to retrieve and generate more accurate responses.

Fine-Tuning with QLoRA: Applies quantization + LoRA for efficient training of Llama-2 on limited GPU resources.

Medical-Specific LLMs: Includes testing with BioMistral for domain alignment.

🛠 Tech Stack

- Python (Pandas for data processing)
- scikit-learn for TF-IDF + similarity
- SentenceTransformers for embeddings
- Hugging Face Transformers for LLMs
- PyTorch for deep learning
- PEFT + QLoRA for efficient fine-tuning

📂 Dataset

We use the Disease-Symptom Prediction dataset from Kaggle:
https://www.kaggle.com/datasets/karthikudyawar/disease-symptom-prediction/data

📑 Project Structure

├── notebook.ipynb        # Full implementation

├── README.md             # Project documentation

├── /data                 # Dataset (Kaggle input)

└── /results              # Fine-tuned model outputs

⚡ GPU Setup (Kaggle)

Go to Runtime → Change runtime type → GPU.
Ensure GPU quota (30 hours/week) is monitored to avoid hitting limits.
Follow these GPU setup instructions

🔑 Key Milestones

Milestone 1: Data preprocessing

- Clean and transform symptom datasets
- Remove duplicates, reshape into usable format

Milestone 2: Rule-Based Chatbot

- TF-IDF vectorization + cosine similarity
- Matches user input to known diseases

Milestone 3: RAG with Embeddings

- Generate embeddings with SentenceTransformers
- Retrieve context + generate answers using Llama-2

Milestone 4: Fine-Tuning LLMs

- QLoRA + PEFT applied to Llama-2
- Domain-specific adaptation with disease-symptom dataset

📚 Concepts Covered

LLMs (Llama-2, BioMistral)

Embeddings & Semantic Search

RAG (Retrieval-Augmented Generation)

TF-IDF & Cosine Similarity

Fine-Tuning with QLoRA & LoRA

Quantization & Parameter-Efficient Training

👩‍💻 Author

Hang Tran

NorthEaset Big Data Innovation Hub https://nebigdatahub.org/
