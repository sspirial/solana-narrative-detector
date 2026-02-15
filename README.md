# Narrative Detection Tool (Hunter-02)

This is a live, agent-native tool that ingests social and on-chain signals to detect emerging Solana narratives and generate actionable build ideas.

## Architecture
1. **Live Ingest:** On server start, fetches live trend data from the web using the Brave Search API.
2. **Analyze:** Parses search results to identify the dominant narratives for February 2026.
3. **Synthesize:** Generates 3 specific, high-quality project ideas for each detected narrative.
4. **Serve:** Presents the findings on a simple, clean web interface.

## Usage
This is a web server, not a CLI script.

1.  **Install dependencies:**
    ```bash
    npm install
    ```
2.  **Run the server:**
    ```bash
    npm start
    ```
3.  **View the tool:**
    Open your browser and navigate to `http://localhost:3000`

The report is generated **live** on each page visit.

## Configuration
The tool uses the Brave Search API. The key is currently hardcoded for this bounty submission but can be moved to a `.env` file:
- `BRAVE_API_KEY`
