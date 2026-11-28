# Hi, I'm Bilal 👋

**AI Engineer in the making**: I build LLM applications and agentic systems with LangChain and LangGraph, and I evaluate them with real numbers for accuracy, cost and latency.
BSIT student at Bahria University Islamabad (graduating 2027).

- 🔭 **Currently building:** Insightex, a timestamp-grounded knowledge base for code-switched lecture videos (my final year project)
- 🤖 **Focus areas:** multi-agent orchestration, tool calling, A2A, human-in-the-loop, RAG (corrective / self-RAG, knowledge-graph retrieval) and LLM evaluation
- 💼 **Open to:** AI Engineer / LLM Engineer roles and internships
- 📫 **Reach me:** [bilalaamirr@gmail.com](mailto:bilalaamirr@gmail.com) · [LinkedIn](https://linkedin.com/in/bilal-aamir)

## 🚀 Featured Projects

### 🧑‍💻 [Multi-Agent PR Reviewer](https://github.com/BilalAamir4/Multi-Agent-PR-Reviewer)
An orchestrator plans each pull-request review and calls bug, security and test specialists as tools. The security specialist runs as a separate **A2A** service, specialists spawn **sub-agents** on large diffs, and tests run in a no-network Docker sandbox. Findings go through **human-in-the-loop** approval with checkpointed crash recovery before being posted to GitHub.
**Result:** recall **0.07 → 0.36** and precision **0.50 → 0.67** over a single agent, on 28 planted bugs (interim).

### 📚 [Agentic RAG Docs Assistant](https://github.com/BilalAamir4/Agentic-RAG-Docs-Assistant) · [Live demo](https://agentic-rag-docs-assistant.vercel.app)
Baseline, corrective and self-RAG pipelines over the LangGraph docs, with hybrid BM25 + dense retrieval, deployed as a streaming FastAPI + React app.
**Result:** the hybrid baseline matched the agentic variants (**90.5%** vs 88.1% and 85.7% correct) at **2–3× lower token cost**.

### 🛡️ [RAG Poisoned Docs: Prompt Injection Defense](https://github.com/BilalAamir4/RAG-Poisoned-Docs)
A local RAG chatbot that demonstrates indirect prompt injection through a poisoned document, with four defenses tested in a 16-combination ablation and 50 Promptfoo trials.
**Result:** only the output filter stopped the attack (**10/10 blocked**), and a reworded injection bypassed all four.

### 🎓 [Insightex](https://github.com/BilalAamir4/Insightex-ASR-Hybrid-RAG-FYP) (Final Year Project, in progress)
Students ask questions about Hindi/Urdu/English lecture videos and get cited answers that jump to the exact moment. Runs locally on an 8 GB GPU: faster-whisper → LLM concept extraction into a NetworkX knowledge graph + BGE-M3/FAISS retrieval, with a graph-or-vector query router.

<details>
<summary><b>Earlier ML projects</b></summary>

- 🎭 **[BERT Sentiment Analysis](https://github.com/BilalAamir4/BERT-Sentiment-Analysis)**: fine-tuned bert-base-uncased on IMDB, 88.88% accuracy
- 📉 **[Customer Churn MLOps](https://github.com/BilalAamir4/Churn-Prediction-MLOps)**: XGBoost + MLflow + Optuna + SHAP end-to-end pipeline
- 🦟 **[Dengue Outbreak Prediction](https://github.com/BilalAamir4/Dengue-Outbreak-Prediction)**: XGBoost / Random Forest + SMOTE, AUC-ROC 0.9945
- 📄 **[Resume Parser](https://github.com/BilalAamir4/Resume-Parcer)**: spaCy NLP pipeline for structured resume extraction

</details>

## 💻 Tech Stack

**LLM & Agents**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

**ML & Deep Learning**
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

**Backend & Deployment**
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## 🏅 Certifications
DeepLearning.AI: [Agentic AI](https://coursera.org/share/ab9f7cfa5ed5751fe11762c89d10d9c2) · [Retrieval Augmented Generation](https://coursera.org/share/8476c5dec1d619f60d6b35b7dbdae591) · [Machine Learning Specialization](https://coursera.org/share/34f2d5ef4070acd2f9a61f182f1d2334) · [Deep Learning Specialization](https://coursera.org/share/712773fd156ec00beff0032736461611)

## 📊 GitHub Stats
![](https://github-readme-stats.shion.dev/api/top-langs/?username=BilalAamir4&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)
