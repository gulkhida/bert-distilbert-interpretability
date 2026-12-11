# bert-distilbert-interpretability
# BERT & DistilBERT: Understanding How Transformer Models Process Language

## About the Project

How do language models understand words in a sentence? Why does a model focus on certain words when making a prediction?

This project explores these questions through practical experiments with pretrained BERT and DistilBERT models.

The main goal is to explore Transformer attention mechanisms and investigate how different interpretability techniques can help us understand word-level contributions to model predictions.

## What Was Done?

### 1. BERT Attention Analysis

- Extracted attention weights from all 12 layers and 12 attention heads of pretrained BERT.
- Visualized attention patterns using heatmaps.
- Investigated how the model attends to the pronoun "it" in two Winograd-style sentences.
- Compared attention patterns across different layers.
- Verified that attention probability rows sum to 1 using softmax.

### 2. SDPA vs. Eager Attention

- Investigated why attention weights were not available with the default SDPA implementation.
- Switched to eager attention to extract and analyze attention weights.

### 3. DistilBERT Model Explainability

Implemented and explored two word-level attribution methods:

- **Occlusion:** Removed individual words and measured changes in the model's positive sentiment score.
- **Gradient × Input:** Used gradients and input representations to estimate word-level contributions to the prediction.

Tested both methods on three sentences, including negation and mixed-sentiment examples, and compared their results.

## Project Objective

The purpose of this project is not simply to obtain predictions from pretrained language models, but to investigate how they process text and how different techniques can help interpret their behavior.

It also explores an important question: do different interpretability methods identify the same words as important?

## Key Findings

- Attention patterns differ across Transformer layers.
- Attention weights provide information about token relationships, but do not fully explain a model's decisions.
- Occlusion and Gradient × Input can identify overlapping as well as different important words.
- Different interpretability methods offer different perspectives on the same prediction.

## Who Can Benefit From This Project?

This project may be useful for:

- Students learning NLP and Transformer architectures.
- Beginners exploring BERT and DistilBERT.
- People interested in Explainable AI (XAI).
- Students who want to understand attention visualization and word-level attribution methods.
- Anyone interested in how language models process and classify text.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Matplotlib
- BERT
- DistilBERT

## What I Learned

Through this project, I gained practical experience in extracting attention weights, visualizing Transformer behavior, working with pretrained NLP models, and implementing model interpretability techniques.

One important lesson was that understanding a model requires more than looking at its attention weights. Comparing different interpretability methods provides a broader perspective on model behavior.

## Project Information

**Type:** Academic Project

**Domain:** Natural Language Processing (NLP) and Explainable AI (XAI)
