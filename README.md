# Medical AI Output Evaluator & ICD-10 Matcher

This repository contains a clinical data annotation and evaluation framework designed to audit and benchmark Clinical Large Language Models (LLMs) against medical gold standards (Human Ground Truth).

## 🚀 Key Features
- **Discrepancy Analysis**: Automated evaluation matrix comparing physician annotations against AI model extractions.
- **Safety Gate & Quality Metrics**: Real-time calculation of clinical precision and automated detection of critical model vulnerabilities (Hallucinations and Omissions).
- **International Standards Alignment**: Rule-based normalization matching raw clinical entities to official **ICD-10** codes.

## 🛠️ Tech Stack
- Python 3
- Pandas (Data structures & transformation)
- Streamlit (Web UI Framework)

## 📦 Local Deployment
If your environment paths are isolated, run the module directly through Python:
`python3 -m streamlit run app.py`