<div align="center">

# 👅 PM Taste Checker

### PRD Quality Grader with Teeth

**Scores your PRD across six dimensions with line-level feedback.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![RAG](https://img.shields.io/badge/RAG-Pipeline-orange.svg)](#)
[![LLM](https://img.shields.io/badge/LLM-Powered-purple.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Scores your PRD across six dimensions with line-level feedback.**

A PRD generator is easy to build. A grader that tells you your problem statement is weak, your success metric is a vanity number, and your edge cases are missing — that's harder.

PM Taste Checker scores your PRD across six dimensions:
1. **Problem Clarity** — Is the problem specific and falsifiable?
2. **User Understanding** — Do you know who this is for and why they care?
3. **Success Metrics** — Are they measurable, meaningful, and not vanity?
4. **Solution Specificity** — Is the solution concrete enough to build from?
5. **Edge Cases** — Have you thought about what breaks?
6. **Trade-off Awareness** — Do you acknowledge what you're NOT doing?

Built on the belief that taste is a learned skill.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **6-Dimension Scoring** | Problem clarity, user understanding, metrics, specificity, edge cases, trade-offs |
| 📝 **Line-Level Feedback** | Points to specific sentences that are weak, vague, or missing |
| 🎯 **Letter Grades** | A-F grading with specific criteria for each level |
| 📋 **PRD Templates** | Example PRDs at each quality level for calibration |
| 🎮 **Demo Mode** | Works without API keys — realistic grading responses |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/pmtaste-checker.git
cd pmtaste-checker
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Paste your PRD (any format — Google Doc, Notion, markdown)**
2. **The grader analyzes each section against 6 quality dimensions**
3. **Get a letter grade with line-level annotations**
4. **Review specific feedback on what's weak and why**
5. **Compare against calibrated examples at each quality tier**

---

## 📁 Project Structure

```
pmtaste-checker/
├── app.py                          # Streamlit entry point
├── src/
│   ├── core/
│   │   ├── grader.py              # 6-dimension PRD quality grading engine
│   │   └── rubric.py              # Scoring rubrics and calibrated examples
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

RAG · LLM Evaluation · Prompt Chaining · Python

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
