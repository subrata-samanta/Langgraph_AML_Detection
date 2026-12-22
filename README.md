# Anti-money laundering (AML) detection with LangGraph and LLMs

A LangGraph workflow that screens a transaction for money-laundering risk. It checks geography, behaviour (including structuring), crypto activity, sanctions and politically exposed persons, reads the documents with an LLM, then scores the case and routes it to a suspicious activity report (SAR) or human review. The repo has nine sample cases to run it on. The country, sanctions and PEP lists are small hard-coded examples, so treat this as a learning project and not a compliance tool.

The article behind this repo: [Decoding money laundering: LangGraph's multi-agent blueprint](https://pub.towardsai.net/decoding-money-laundering-langgraphs-multi-agent-blueprint-699e4b541083) (Towards AI).

## 🏗️ System Architecture

![AML Detection System Architecture](https://github.com/subrata-samanta/Langgraph_AML_Detection/blob/main/graph.png)

The system implements a state-based graph workflow with these key components:

- 📊 **State Management**: [`AMLState`](aml_langgraph.py) class handling transaction data and analysis results
- 🎯 **Risk Assessment Nodes**:
  - 📄 Document Analysis
  - 🌍 Geographic Risk Assessment
  - 👤 Behavioral Analysis
  - 💰 Crypto Risk Analysis
  - ⚠️ Sanctions Screening
  - 👔 PEP Screening
- 🔄 **Decision Routing**: Smart paths based on risk levels and transaction types

## ✨ Features

### 🔑 Core Functionality
- 📈 Graph-based transaction analysis workflow
- ⚡ Real-time risk scoring and assessment
- 🎯 Multi-factor AML detection:
  - 🌎 Geographic risk assessment
  - 🔍 Behavioral pattern analysis
  - 📝 Document verification
  - 🪙 Cryptocurrency monitoring
  - 👥 PEP screening
  - 🚫 Sanctions checking

### 🚀 Advanced Capabilities
- 📑 Automated SAR generation
- 🔍 Enhanced due diligence workflows
- 🎯 Risk-based routing
- 📄 Document analysis using LLM
- ⚙️ Configurable risk thresholds

## 🛠️ Setup

1. Clone the repo and install dependencies:
```sh
git clone https://github.com/subrata-samanta/Langgraph_AML_Detection.git
cd Langgraph_AML_Detection
pip install -r requirements.txt
```

2. Set environment variables:
```sh
export GROQ_API_KEY=your_api_key_here
```

3. Prepare data:
- Add `sample_cases.json` to root directory
- Match provided test case format

## 💻 Usage

```python

from aml_langgraph import run_analysis

# Sample transaction
transaction = {
    "amount": 9500,
    "origin_country": "US",
    "destination_country": "CA",
    "parties": ["retail_chain_inc"],
    "timestamp": "2025-03-27T19:20:16.639571"
}

# Sample customer data
customer = {
    "name": "James Smith",
    "account_age_days": 120,
    "transaction_history": []
}

# Run analysis
run_analysis(transaction, customer)
```

## ⚙️ Configuration

Customize risk parameters:
- 🌍 High-risk countries
- 💰 Tax haven jurisdictions
- ⚠️ Sanctioned entities
- 🕸️ Darknet identifiers
- 📊 Risk scoring weights

Edit in the [configuration section](aml_langgraph.py).

## 📊 Output

Generated analysis includes:
- 📈 Risk scores (0-100)
- 🔄 Decision path visualization
- ⚠️ Triggered alerts
- 🤖 LLM analysis results
- 📝 SAR status
- 👥 Review requirements

## 🤝 Contributing

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Submit Pull Request

## 📄 License

MIT License

## Related projects

- [Portfolio-Management-LangGraph](https://github.com/subrata-samanta/Portfolio-Management-LangGraph): portfolio optimisation workflow with LangGraph, FRED data and Neo4j
- [Adaptive-RAG](https://github.com/subrata-samanta/Adaptive-RAG): LangGraph agent that routes each question to a vector store or web search
- [Chatbot-NeMo-Guardrails](https://github.com/subrata-samanta/Chatbot-NeMo-Guardrails): banking assistant with NeMo Guardrails on Azure OpenAI
