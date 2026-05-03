# NextCure Intelligence System v0.8

CEO-facing Streamlit prototype for the NextCure Market Positioning Layer.

## What v0.8 adds

- Advanced technical intelligence engine for NXTC and peers
- EMA20 / EMA50 / EMA200 structure read
- RSI/MACD momentum interpretation
- Volume-based accumulation/distribution read
- Exhaustion/divergence-style checks
- Technical setup score, 0-10
- Peer technical comparison
- Catalyst timing map comparing NXTC events against peer read-through events
- Technical + catalyst alignment signal
- Clear window definitions replacing vague “mixed window” language

## Product principle

Michael should not operate analyst toggles. He presses START ANALYSIS and receives a clear readout. Backend defaults control ticker sets, indicators, peer channels, catalyst maps, and scoring.

## Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
streamlit run app.py
```

## Future backend hook

Catalysts are curated in v0.8, but this is a bridge only. The schema is designed for future automated ingestion from company IR pages, ClinicalTrials.gov, SEC filings, conference abstract pages, and licensed news APIs.
