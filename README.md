Microsoft_Foundry_Invoice_Extraction_Visualization

A modern AI-powered workflow visualization demonstrating how Microsoft Foundry orchestrates Azure AI Language Service, Azure Document Intelligence, and a Code Interpreter Tool to extract, redact, analyze, and visualize invoice data — culminating in a bar graph with helpful insights.

📌 # Overview
This project showcases an end‑to‑end automated pipeline for invoice processing using Microsoft Foundry. It visually explains how Foundry agents coordinate Azure AI services to redact sensitive information, extract structured invoice fields, and generate meaningful visual insights from the data.

🧩 # Tools & Technologies Used
Microsoft Foundry Components
Foundry Agent – Orchestrates workflow execution and service coordination

Code Interpreter Tool – Executes user queries and generates charts

Azure AI Services
Azure AI Language Service

Text understanding

PII masking

Semantic interpretation of user queries

Azure Document Intelligence

High‑accuracy invoice parsing

Field extraction (totals, dates, vendor info, line items)

Visualization
Python-based chart generation via the Code Interpreter Tool

Bar graph output with insights derived from invoice totals

🎯# Problem Statement
Organizations often deal with large volumes of invoices that require manual review, redaction, and analysis. This process is slow, error‑prone, and difficult to scale.
The goal of this project is to automate invoice extraction, secure redaction, and insight generation using Microsoft Foundry and Azure AI services — enabling fast, reliable, and privacy‑safe financial analytics.

🎨 # Design Decisions & Trade-offs
1. Azure Document Intelligence for Extraction
Decision: Use Azure’s pretrained invoice models

Pros: High accuracy, minimal setup

Trade-off: Higher cost compared to custom OCR

2. PII Masking via Language Service
Decision: Redact sensitive fields before processing

Pros: Strong compliance and privacy guarantees

Trade-off: Adds preprocessing latency

3. Foundry Agent for Orchestration
Decision: Centralized workflow automation

Pros: Clean integration, modular design

Trade-off: Requires initial configuration overhead

4. Code Interpreter for Visualization
Decision: Generate charts dynamically from extracted data

Pros: Flexible, user-driven insights

Trade-off: Limited to supported chart types and libraries

📊 # Evaluation Metrics
Metric	Description
Extraction Accuracy	% of correctly parsed invoice fields
Latency	Time from upload → visualization
Scalability	Number of invoices processed concurrently
Security Compliance	PII masking effectiveness, RBAC adherence
User Query Success Rate	% of queries correctly interpreted


💰 # Cost Estimation
Approximate monthly cost for 10,000 invoices:

Component	Estimated Cost
Azure Document Intelligence	$150–$200
Azure AI Language Service	$50–$80
Foundry Agent + Storage	$30–$50
Compute + Visualization	$20–$40
Total	$250–$370/month


Costs vary based on region, usage, and scaling.

🔒 # Security Considerations
PII Masking ensures sensitive data never leaves secure boundaries

TLS encryption for all API calls

Azure Managed Identities for secure authentication

RBAC to restrict access to Foundry agents and storage

Audit logs for document access and workflow execution

No raw invoice data stored beyond processing lifecycle

🚀 # Deployment Instructions
1. Clone the Repository
bash
git clone https://github.com/<your-username>/foundry-workflow-visualizer.git
cd foundry-workflow-visualizer
2. Set Up Azure Resources
Provision:

Azure AI Language Service

Azure Document Intelligence

Foundry Agent

Storage Account

3. Configure Environment Variables
Create a .env file:

Code
AZURE_LANGUAGE_KEY=
AZURE_LANGUAGE_ENDPOINT=
AZURE_DOC_INTELLIGENCE_KEY=
AZURE_DOC_INTELLIGENCE_ENDPOINT=
FOUNDRY_AGENT_ENDPOINT=
4. Deploy to Azure
Using Azure App Service:

bash
az webapp up --name foundry-visualizer --resource-group <your-group>
Or deploy via Azure Container Apps for scalable workloads.

5. Run the Workflow
Upload invoices → Foundry orchestrates extraction → Code Interpreter generates bar graph → Insights displayed.

🔮 # Future Improvements
Multi-language invoice support

Power BI integration for richer dashboards

Real-time anomaly detection (fraud, unusual totals)

Support for additional document types (receipts, purchase orders)

User authentication & role-based dashboards

Automated trend analysis across months/years

Exportable reports (PDF, CSV, Excel)
