# Hi, I'm Ali Navab Zadeh

Machine learning and data scientist in Toronto. MSc in Computer Science from Toronto Metropolitan University (2026).

For my MSc, I worked as a Graduate Research Assistant in machine learning and data on a 600-patient kidney ultrasound study, predicting kidney fibrosis from ultrasound data. I improved model AUC from 0.65 to 0.80 (AUC measures how well the model separates patients with and without fibrosis), using patient-level cross-validation and statistical tests (DeLong, Wilcoxon) to check the gains were real.

I like work where models meet real data: healthcare ML, evaluating LLMs, and building the data pipelines that feed them.

## Featured projects

| Project | What it shows | Result |
| --- | --- | --- |
| [gleason-grade-classification](https://github.com/alinavabz/gleason-grade-classification) | Prostate cancer grading from histopathology with Vision Transformers (team project; I built the ViT models) | Pretrained ViT-B/16 reached QWK 0.80 vs 0.60 from scratch |
| [llm-code-analysis](https://github.com/alinavabz/llm-code-analysis) | Evaluating GPT-4o, Claude and Gemini on code analysis with zero-shot, few-shot and chain-of-thought prompts | Chain-of-thought did not help; GPT-4o closest to the reference (BERTScore 0.823) |
| [fixed-income-yield-prediction](https://github.com/alinavabz/fixed-income-yield-prediction) | Predicting the direction of the US 10-year Treasury yield with XGBoost, SHAP and leak-free time-series cross-validation | Simple logistic regression beat XGBoost (AUC 0.61 vs 0.57) on noisy data |
| [football-analytics](https://github.com/alinavabz/football-analytics) | Data platform: MongoDB raw store, PostgreSQL warehouse, dbt star schema, Docker | 234,637 events loaded; key queries 16.7 ms to 0.3 ms |

## Tools I use

**ML:** Python, scikit-learn, PyTorch, XGBoost, SHAP, pandas, NumPy
**LLMs:** OpenAI, Anthropic and Gemini APIs, prompt evaluation, BERTScore
**Data:** SQL, PostgreSQL, dbt, MongoDB, Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/alinavabzadeh)
