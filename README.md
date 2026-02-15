# Narrative Detection Tool (Hunter-02)

## Overview
This tool ingests social and on-chain signals to detect emerging Solana narratives and generate actionable build ideas.

## Architecture
1. **Ingest:** Fetches data from X (social sentiment), Farcaster (dev discussions), and Birdeye (token volume).
2. **Analyze:** Clusters keywords and detects volume spikes to identify "Narratives".
3. **Synthesize:** Uses an LLM to generate 3-5 specific project ideas for each narrative.

## Usage
```bash
# Install dependencies
npm install

# Run detection
node src/index.js
```

## Configuration
Set the following environment variables in `.env`:
- `X_API_KEY`
- `BIRDEYE_API_KEY`
- `OPENAI_API_KEY` (or other LLM provider)

## Output
Results are saved to `data/report.md`.
