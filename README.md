# 🐛 n8n Bug Generator

An intelligent n8n workflow that automatically generates structured bug reports from raw log data using AI. Transform messy logs into production-ready defect reports instantly!

## 📋 Overview

This workflow leverages the power of Groq's AI models to analyze log entries and generate comprehensive, well-structured bug reports following QA best practices.

## 🎯 Features

- **Automated Log Analysis**: Parses raw log data and extracts key information
- **Smart Severity Detection**: Automatically determines severity based on HTTP status codes
- **Structured Output**: Generates reports in a consistent, readable format
- **Anti-Hallucination Rules**: Ensures only factual information from logs is used
- **Production-Ready**: Generates reports suitable for JIRA, GitHub Issues, or any bug tracking system

## 🔧 Workflow Architecture

```mermaid
flowchart TD
    A[Chat Trigger<br/>User Input] --> B[AI Agent]
    B --> C[Groq Chat Model<br/>GPT-OSS-120B]
    C --> D[Structured Bug Report]
    
    style A fill:#ff6b6b,color:#fff
    style B fill:#4ecdc4,color:#fff
    style C fill:#45b7d1,color:#fff
    style D fill:#96ceb4,color:#fff
```

## 📊 Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant CT as Chat Trigger
    participant AA as AI Agent
    participant GM as Groq Model
    
    U->>CT: Submit Log Entry
    CT->>AA: Forward Input
    AA->>GM: Analyze with Prompt
    GM->>AA: Structured Analysis
    AA->>U: Bug Report Output
    
    Note over AA,GM: Anti-Hallucination<br/>Rules Applied
```

## 🧠 AI Processing Logic

```mermaid
flowchart LR
    A[Log Input] --> B{HTTP Status}
    B -->|5xx| C[Severity: High]
    B -->|4xx| D[Severity: Medium]
    B -->|Other| E[Severity: Unknown]
    
    C --> F[Generate Report]
    D --> F
    E --> F
    
    F --> G[Title + Severity +<br/>Steps + Expected +<br/>Actual]
    
    style A fill:#ffeaa7
    style B fill:#74b9ff
    style C fill:#ff7675
    style D fill:#fdcb6e
    style E fill:#dfe6e9
    style F fill:#a29bfe
    style G fill:#55efc4
```

## 📄 Output Format

The workflow generates reports in this exact structure:

```
Title: "<Concise issue summary derived strictly from log>" |
Severity: <High/Medium/[UNKNOWN]> |
Steps: <HTTP method and endpoint from log> |
Expected: <200 OK response or [UNKNOWN]> |
Actual: <Exact failure behavior from log>
```

## 🚀 Usage

1. **Import the workflow** into your n8n instance
2. **Configure Groq credentials** (API key required)
3. **Activate the workflow**
4. **Send log data** via chat input
5. **Receive structured bug report** instantly!

## 🛠️ Configuration

### Required Credentials

- **Groq API Key**: Required for AI model access

### Nodes

| Node | Type | Purpose |
|------|------|---------|
| When chat message received | Trigger | Accepts user log input |
| AI Agent | Processing | Orchestrates AI analysis |
| Groq Chat Model | AI Model | GPT-OSS-120B for log analysis |

## 🎨 Prompt Engineering

The workflow uses carefully crafted prompts with:

- **Strict anti-hallucination rules**
- **Logical severity mapping** (5xx → High, 4xx → Medium)
- **Structured output requirements**
- **No assumption constraints**

## 📝 Example

### Input
```
POST /api/orders 500 Internal Server Error - Database connection timeout
```

### Output
```
Title: "POST /api/orders - Database connection timeout" |
Severity: High |
Steps: POST /api/orders |
Expected: 200 OK response |
Actual: 500 Internal Server Error - Database connection timeout
```

## 🔒 Security & Compliance

- ✅ No data stored permanently
- ✅ Only uses provided log data
- ✅ No external API calls except Groq
- ✅ No PII assumptions or fabrications

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## 📜 License

MIT License - feel free to use in your projects!

---

<p align="center">Built with ❤️ for QA Engineers</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Groq-4CAF50?style=for-the-badge&logo=openai&logoColor=white" alt="Groq"/>
</p>
