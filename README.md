# Hi, I'm Koffi Désiré Soussou

**Applied Scientist / ML Engineer** · Data science student at Télécom Paris

I build and evaluate machine learning systems, with a current focus on retrieval, generative models, representation learning, and trustworthy AI. I care about reproducible experiments, explicit baselines, failure analysis, and systems that make their evidence visible.

## Selected work

### [FinNexus](https://github.com/desire-del/finnexus) — Evidence-grounded financial RAG

An engineering and research system for SEC filings with versioned ingestion, dense and lexical retrieval, cited generation, and FinanceBench evaluation.

- Implemented dense, PostgreSQL FTS, BM25, and weighted-RRF retrieval.
- Built a shared evaluation path with Hit@K, Recall@K, and MRR@K.
- Current dense baseline: **79.41% Hit@20** and **77.21% Recall@20** on 136 SEC-compatible FinanceBench cases.

### [Medical Question Summarization](https://github.com/desire-del/clinical_text_sum) — Parameter-efficient NLP

Fine-tuned Flan-T5-Large with LoRA on MEQSum to summarize complex consumer health questions while preserving their clinical intent.

- Improved ROUGE-L from **0.2375** for the reported T5 baseline to **0.7288**.
- Published the [model](https://huggingface.co/autodidacte228/meqsum-lora-T5-finetuned) and a [Hugging Face demo](https://huggingface.co/spaces/autodidacte228/meq-sum-T5-lora).

### [XAIPneumonia](https://github.com/desire-del/xaipneumonia) — Computer vision and explainability

A modular chest X-ray classification project combining a VGG-style model with Grad-CAM, SHAP, and LIME explanations, plus an interactive Dash application.

### [From-Scratch Machine Learning](https://github.com/desire-del/ml-scratch) — Fundamentals through experiments

NumPy implementations of classic ML algorithms, accompanied by timing experiments, decision boundaries, and bias-versus-variance analysis.

## Currently exploring

- Retrieval failure analysis and ranking improvements for FinNexus.
- Controlled autoencoder and variational-autoencoder experiments.
- Reproducible deep-learning workflows in PyTorch.

## Toolbox

`Python` · `PyTorch` · `TensorFlow` · `NumPy` · `PostgreSQL` · `pgvector` · `Docker` · `ML evaluation` · `NLP` · `Computer vision` · `RAG`

## Connect

[LinkedIn](https://linkedin.com/in/desiresoussou/) · [Hugging Face](https://huggingface.co/autodidacte228)
