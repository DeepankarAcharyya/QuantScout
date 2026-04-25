# QuantScout 📈

QuantScout is an agentic financial intelligence platform designed for high-precision due diligence and automated fundamental analysis. It bridges the gap between raw market data and actionable investment theses using stateful reasoning loops.

## 🚀 Core Features

- **Deterministic Financial Logic:** Unlike standard LLMs, QuantScout uses code-execution tools to calculate financial ratios, ensuring 100% mathematical accuracy.
- **Stateful Research Graphs:** Built with [LangGraph](https://langchain-ai.github.io/langgraph/), the agent performs multi-step "deep dives" into balance sheets, income statements, and cash flow reports.
- **Live Market Connectivity:** Leverages the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) to connect directly to real-time financial APIs and local proprietary spreadsheets.
- **Verifiable Audit Trail:** Every insight is linked to specific SEC filings or data points retrieved during the session, eliminating black-box hallucinations.

## 🛠️ Tech Stack

- **Orchestrator:** LangGraph (Recursive reasoning & validation)
- **Data Protocol:** MCP (Market API connectors & File system access)
- **Model:** Claude 3.5 Sonnet / GPT-4o
- **Backend:** Python (Logic engine) & Golang (Data ingestion)

## 📂 Project Structure

```text
├── src/
│   ├── graphs/         # LangGraph node & edge definitions
│   ├── tools/          # Financial math & API wrappers
│   ├── mcp/            # MCP server implementation
│   └── reports/        # Automated synthesis logic
├── data/               # Local cache & reference documents
└── main.py             # CLI entry point
```

## 🏗️ Getting Started

### Prerequisites
- Python 3.11+
- Financial API Keys (Alpha Vantage, Polygon, or Yahoo Finance)
- OpenAI or Anthropic API Key

### Installation
1. Clone the repo:
   ```bash
   git clone [https://github.com/DeepankarAcharyya/QuantScout.git](https://github.com/DeepankarAcharyya/QuantScout.git)
   cd QuantScout
   ```
2. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```

## 🎯 2026 Roadmap
- [ ] Integration with personal portfolio tracking via MCP.
- [ ] Sentiment Analysis module for earnings call transcripts.
- [ ] Automated PDF report generation using React-based templates.

---
*Developed for advanced equity research and quantitative analysis.*
