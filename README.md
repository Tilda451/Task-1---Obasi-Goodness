# Rule-Based AI Chatbot

> *DecodeLabs Industrial Training | Project 1*

---

## Description

ARIA (Automated Rule-based Intelligence Assistant) is a rule-based AI chatbot built using pure Python logic — no machine learning, no external libraries.

It simulates human conversation through deterministic decision-making, using a dictionary-based knowledge base for O(1) intent lookup. This project demonstrates the foundational architecture that powers real-world AI guardrails used in systems like NVIDIA NeMo and Llama Guard.

Key concepts applied:
- IPO Model (Input → Process → Output)
- Input sanitization & normalization
- Hash map-based intent matching (O(1) vs O(n) if-elif ladder)
- Continuous loop with a clean exit strategy

---

## How to Run

### Option 1 — Jupyter Notebook (Recommended)
1. Open `Rule-based AI chatbot.ipynb` in VS Code or Jupyter Lab
2. Run all cells with `Ctrl + Shift + P` → "Run All Cells"
3. Interact with the chatbot in the last cell's input box

### Option 2 — Python Script
```bash
python chatbot.py
```

### Requirements
- Python 3.x
- Jupyter (for `.ipynb`): `pip install notebook`

---

## Supported Commands

| You type | ARIA responds |
|---|---|
| `hello` / `hi` / `hey` | Greeting |
| `how are you` | Status check |
| `what is ai` | AI definition |
| `what is machine learning` | ML explanation |
| `what is deep learning` | DL explanation |
| `tell me a joke` | 😄 |
| `what can you do` | Capability list |
| `help` | Available topics |
| `exit` / `quit` / `bye` | End session |

---

## Architecture

```
User Input
    ↓
Sanitization (.lower().strip())
    ↓
Dictionary Lookup  →  Match Found  →  Instant Response
                   →  No Match     →  Fallback Response
    ↓
Output → Loop back
```

---

## Author
Goodness Obasi
Built as part of the DecodeLabs AI Industrial Training Program — Batch 2026
