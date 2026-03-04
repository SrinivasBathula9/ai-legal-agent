# Personal AI Lawyer Assistant — Lending Regulations

> **Jurisdiction:** Lending Regulations and all dependent legislation
> **Purpose:** AI assistant that analyzes civil lending cases, audits default judgments, and forensically reconstructs loan ledgers to detect unlawful charges.

---

## Modules

| Module | Input | Purpose |
|---|---|---|
| **Core Case Analyzer** | Case narrative | Identifies issues, applies relevant laws, maps consequences |
| **DJAM** (Default Judgment Analysis) | Court judgment PDF/text | Validates service, recalculates lawful sum, rates set-aside grounds |
| **LSAM** (Loan Statement Audit) | Statement PDF/CSV/Excel | Rebuilds compliant ledger, detects discrepancy types |

---

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env — set ANTHROPIC_API_KEY and optionally OPENAI_API_KEY or VOYAGE_API_KEY
```

### 3. Populate the knowledge base
Place relevant legislation and court rules in the following directories:
- `knowledge_base/primary_acts/`
- `knowledge_base/subsidiary_legislation/`
- `knowledge_base/court_rules/`

### 4. Start Qdrant (local)
```bash
docker run -p 6333:6333 qdrant/qdrant
```

### 5. Ingest laws into Qdrant
```bash
python -m src.ingestion.embedder knowledge_base
```

### 6. Run the UI
```bash
streamlit run src/ui/app.py
```

---

## Run Tests
```bash
pytest tests/test_calculators.py tests/test_ledger_tools.py -v
```

---

## Key Legal Caps (Lending Regulations)

| Rule | Cap |
|---|---|
| Max interest | 4%/month |
| Max late fee | $60/month per overdue instalment |
| Max admin fee | 10% of principal, one-time |
| Aggregate cap | Total (interest + fees) ≤ 100% of principal |
| Unsecured loan cap | Based on borrower income |
| Unlicensed lending penalty | Significant fines + potential imprisonment |

---

## Architecture

```
src/
├── state.py              AgentState (unified TypedDict)
├── router.py             Routes input to correct modules
├── graph.py              LangGraph StateGraph assembly
├── agents/
│   ├── core/             Nodes 1–7 (case → memo)
│   ├── djam/             Nodes A–E (judgment parser → action plan)
│   └── lsam/             Nodes P–U (statement parser → audit report)
├── tools/
│   ├── calculators.py    Interest/fee/cap calculators (Decimal)
│   ├── ledger_tools.py   Parallel ledger builder + comparison engine
│   ├── search_law.py     Qdrant RAG retrieval
│   └── memo_generator.py Report formatter
└── ingestion/
    ├── parser.py         HTML/PDF/TXT → sections
    ├── chunker.py        Sections → metadata-rich chunks
    └── embedder.py       Chunks → Qdrant vectors
```

---

**DISCLAIMER:** This system is for informational and reference purposes only. It does not constitute legal advice. For formal legal advice, consult a qualified lawyer or your local regulatory authority.
