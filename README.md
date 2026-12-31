# FlowSentinel AI

### AI-Powered Workflow Monitoring & Incident Detection System

FlowSentinel AI monitors automation workflows, detects technical and silent business failures, generates AI-powered incident diagnoses, and sends automated email alerts.

## Problem Statement

Traditional workflow monitoring may report a successful execution even when the expected business outcome is not achieved.

For example, a workflow may successfully execute but process only 6 out of 10 expected records. FlowSentinel detects this discrepancy and generates an actionable incident report.

## Key Features

- Silent business failure detection
- Technical failure detection
- Gemini-powered incident diagnosis
- Structured incident reports
- Rule-based fallback when AI is unavailable
- Execution and incident history
- Automated Gmail notifications
- Alert tracking
- Interactive monitoring dashboard
- Business success rate and throughput analytics

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Gemini | AI incident diagnosis |
| JavaScript | Business validation and analytics |
| REST API & Webhooks | System integration |
| n8n Data Tables | Persistent storage |
| HTML, CSS, JavaScript | Monitoring dashboard |
| Gmail API | Incident notifications |

## System Architecture

```mermaid
flowchart TD
    A[Demo Workflow] --> B[Monitoring Webhook]
    B --> C[Business Validation]
    C --> D[Execution Storage]
    C --> E{Incident Detected?}
    E -->|Yes| F[Gemini AI Agent]
    F -->|Success| G[Structured Report]
    F -->|Error| H[Rule-Based Fallback]
    G --> I[Normalize Report]
    H --> I
    I --> J[Incident Storage]
    J --> K{Alert Required?}
    K -->|Yes| L[Gmail Notification]
    D --> M[Dashboard API]
    J --> M
    M --> N[Monitoring Dashboard]
```

## Verified Test Results

| Metric | Result |
|---|---:|
| Recorded executions | 5 |
| Healthy executions | 3 |
| Business failures | 2 |
| Business success rate | 60% |
| Business throughput | 84% |
| Historical incidents | 6 |
| Alerts marked sent | 6 |

Results are based on simulated workflow data. Historical incidents include earlier tests.

## Repository Structure

```text
FlowSentinel-AI/
├── index.html
├── README.md
├── .gitignore
├── workflows/
│   ├── incident-monitor.json
│   ├── dashboard-api.json
│   └── demo-lead-processor.json
├── screenshots/
└── docs/
```

## Getting Started

1. Clone this repository.
2. Import the workflow JSON files into n8n.
3. Configure your own Gemini and Gmail credentials.
4. Create and configure the required n8n data tables.
5. Update the webhook configuration.
6. Run the sample workflow.
7. Start the local dashboard:

```bash
python -m http.server 8000
```

8. Open http://localhost:8000 and connect the dashboard using your n8n test webhook.

## Security

Configure your own credentials and environment-specific settings. Never commit API keys, authentication tokens or private webhook credentials.

## Project Status

Functional prototype with tested incident detection, AI diagnosis, email notifications and local dashboard integration.

Production deployment and authenticated API access are planned improvements.

## Author

**Sai Kumar Naik Dungavath**

AI Automation & Agentic AI Engineering Portfolio Project.