# diabetes-rag-classifier

A diabetes risk prediction pipeline that pairs a decision-tree classifier trained on EHR lab/vital data with a retrieval-augmented generation (RAG) step over PubMed abstracts. For a given patient, the classifier predicts diabetic vs. non-diabetic and surfaces its top features; the RAG step retrieves the most relevant biomedical abstracts and uses a local Ollama model to generate a short clinical rationale.

## Pipeline

1. Train a decision tree on processed EHR features (BP, urea nitrogen, creatinine, calcium, sodium) with grid-searched hyperparameters.
2. Predict on a sample patient and extract the top-3 most important features driving the prediction.
3. Build a query string from the prediction + key features.
4. Retrieve the top-k matching PubMed abstracts via cosine similarity over `nomic-embed-text` embeddings.
5. Generate a short clinical explanation with `llama3.2` through the Ollama API.

## Requirements

- Python 3.10+ with `pandas`, `numpy`, `scikit-learn`, `requests`, `openpyxl`
- A local [Ollama](https://ollama.com) server running `nomic-embed-text` and `llama3.2`
- The processed EHR Excel file referenced by `zpath` in the notebook

## Run

Open `diabetes_rag_classifier.ipynb`, update `zpath` to point at your local data, make sure `ollama serve` is running, then execute the cells.
