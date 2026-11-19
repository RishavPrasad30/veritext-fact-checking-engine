# VeriText - Hybrid AI & Knowledge-Grounded Claim Verification Engine

FastAPI + MongoDB claim verification pipeline combining lexical/sequence models (1D-CNN, BiLSTM, Self-Attention) with external RSS and Knowledge Graph grounding.

## Quickstart
```bash
pip install -r requirements.txt
uvicorn app:app --reload --port 8001
```
