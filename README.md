
# SYNAPSE — Intelligent Workflow Automation

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E)
![JSON](https://img.shields.io/badge/Data-JSON-333333)
![Status](https://img.shields.io/badge/Status-Tested-success)
![Workflows](https://img.shields.io/badge/Workflows-5%20%2B%201-blue)

## Overview

SYNAPSE is a modular workflow automation project designed to demonstrate business process automation, data processing, compliance validation, intelligent routing, financial reporting, and automated error monitoring.

Built with n8n and JavaScript, the project combines rule-based decision-making, structured data transformation, conditional logic, and event-driven workflow integration.

## Core Capabilities

- Data validation and transformation
- Automated compliance assessment
- Rule-based decision-making
- Multi-branch workflow routing
- Financial calculations and reporting
- Automated text file generation
- Webhook integration
- Event-driven error monitoring
- Structured incident reporting

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| JavaScript | Business logic and data processing |
| JSON | Structured data exchange |
| Node.js | Runtime environment |
| Webhooks | Event-driven execution |
| Git | Version control |
| GitHub | Repository and documentation |

## Workflow Architecture

### 01 — Data Pipeline

Processes transaction records, validates required fields, and separates approved and rejected transactions.

**Execution results:**

- Transactions processed: 5
- Approved: 3
- Rejected: 2

**Architecture:**

Manual Trigger → Load Transactions → Validate Transactions → Conditional Validation → Approved / Rejected

### 02 — Compliance Monitor

Evaluates supplier eligibility based on documentation completeness, environmental licensing, and risk scores.

**Execution results:**

- Suppliers evaluated: 5
- Approved: 3
- Manual review required: 2

The compliance rules are illustrative and configurable.

### 03 — Intelligent Routing

Classifies incoming requests and automatically assigns them to the appropriate department according to category and severity.

| Department | Requests |
|---|---:|
| Finance | 1 |
| Security | 2 |
| Technical Support | 1 |
| Legal | 1 |
| Manual Review | 1 |

The workflow also assigns response deadlines and recommended actions.

### 04 — Automated Reporting

Transforms financial data into structured business metrics and generates a downloadable financial report.

**Financial results:**

| Metric | Value |
|---|---:|
| Total Revenue | $96,000 |
| Product Costs | $34,050 |
| Operating Expenses | $27,800 |
| Total Expenses | $61,850 |
| Gross Profit | $61,950 |
| Operating Profit | $34,150 |
| Operating Profit Margin | 35.57% |

**Highest Revenue Product:** Automation Solutions

**Architecture:**

Manual Trigger → Load Financial Data → Calculate Financial Metrics → Generate Financial Report → Export Financial Report

### 05 — Error Monitoring

An event-driven workflow that automatically captures and processes execution failures from connected n8n workflows.

Captured information includes:

- Incident ID
- Detection timestamp
- Workflow ID and name
- Execution ID and URL
- Failed node
- Error message
- Incident status
- Assigned priority
- Responsible department
- Recommended action
- Resolution status

**Validated execution results:**

| Test | Result |
|---|---|
| Webhook execution | Successful |
| Controlled failure | Detected |
| Error workflow activation | Successful |
| Incident data extraction | Successful |
| Incident classification | Successful |
| Monitoring execution 1 | 32 ms |
| Monitoring execution 2 | 28 ms |

### 06 — Error Test

An auxiliary workflow designed to generate a controlled execution failure and validate the Error Monitoring workflow.

**Architecture:**

Webhook → Stop and Error → Error Monitoring

This workflow should remain unpublished when testing is not required.

## System Architecture

```mermaid
flowchart TD
    A[Input Data] --> B[Data Pipeline]
    A --> C[Compliance Monitor]
    A --> D[Intelligent Routing]
    A --> E[Automated Reporting]

    B --> F[Validated Records]
    C --> G[Compliance Decisions]
    D --> H[Department Assignment]
    E --> I[Financial Report]

    J[Error Test Webhook] --> K[Controlled Failure]
    K --> L[Error Monitoring]
    L --> M[Structured Incident]
```

## Project Structure

```text
synapse-automation/
├── assets/
├── data/
├── docs/
├── workflows/
│   ├── 01-data-pipeline.json
│   ├── 02-compliance-monitor.json
│   ├── 03-intelligent-routing.json
│   ├── 04-automated-reporting.json
│   ├── 05-error-monitoring.json
│   └── 06-error-test.json
├── .gitignore
└── README.md
```

## Installation

### Requirements

- Node.js compatible with n8n
- npm
- n8n
- Git

### Clone the repository

```bash
git clone https://github.com/gracyehez/synapse-automation.git
cd synapse-automation
```

### Install n8n

```bash
npm install -g n8n@2.50.7
```

### Start n8n

```bash
n8n start
```

Open:

```text
http://localhost:5678
```

Import the JSON files from the workflows directory using the n8n workflow import functionality.

## Reproducing the Error Monitoring Test

1. Import workflows 05 and 06.
2. Publish the Error Monitoring workflow.
3. Open the Error Test workflow settings.
4. Select Error Monitoring as the Error Workflow.
5. Save the configuration.
6. Publish Error Test.
7. Access the following local URL:

```text
http://localhost:5678/webhook/synapse-error-test
```

8. Open the Error Monitoring execution history.
9. Verify the generated incident data.
10. Unpublish Error Test after validation.

Workflow references may need to be reassigned after importing into a different n8n instance.

## Security and Privacy

- No credentials are required by the included workflows.
- No API keys or authentication tokens are included.
- Business datasets are fictional.
- The test webhook is intended for local use only.
- Sensitive configuration files are excluded through `.gitignore`.

## Current Scope and Limitations

SYNAPSE is a functional automation portfolio project, not a production enterprise platform.

The first four workflows use predefined sample datasets. Error Monitoring captures actual n8n execution failures.

Incident priorities and department assignments are currently rule-based or predefined.

External notifications, persistent incident databases, live business data integrations, and production authentication are not implemented.

## Future Improvements

- REST API integration
- Database connectivity
- Persistent incident management
- Automated email notifications
- Scheduled workflow execution
- Dynamic risk assessment
- AI-assisted classification
- Automated testing
- Production security controls

## Development Status

| Workflow | Status |
|---|---|
| Data Pipeline | Tested |
| Compliance Monitor | Tested |
| Intelligent Routing | Tested |
| Automated Reporting | Tested |
| Error Monitoring | Tested |
| Error Test | Validated |

## Author

**Graciela Yehezkeli**

Developer focused on workflow automation, data processing, business logic, compliance, and intelligent systems.

GitHub: [gracyehez](https://github.com/gracyehez)
