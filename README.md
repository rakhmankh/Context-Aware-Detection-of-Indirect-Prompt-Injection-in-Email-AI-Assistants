# Context Aware Detection of Indirect Prompt Injection in Email AI Assistants

Goal of Our Work

The goal of this project is to design and evaluate a context-aware detector for indirect prompt injection in email AI assistants. Specifically, we test whether adding local context (1–2 surrounding sentences) reduces false alarms on legitimate work requests and missed attacks compared to isolated-sentence classification. We benchmark TF-IDF baselines against neural models (BiLSTM/1D-CNN, DistilBERT) using PR-AUC, F1, Recall, and FPR under a leakage-free split, and evaluate robustness across attack positions and unseen benchmarks (InjecAgent, AgentDojo).
