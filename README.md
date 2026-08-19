# UiPath Invoice Analysis Agent

## 📌 Project Overview

This project is a UiPath automation that uses a UiPath Agent to analyze invoice documents and extract relevant invoice information.

The workflow downloads an invoice PDF from a UiPath Storage Bucket, passes the invoice file to an Agent for analysis, receives the analysis result, and logs the generated output.

## 🔄 Workflow

The automation follows these steps:

1. **Manual Trigger**
   - Starts the workflow manually.

2. **Download Storage File**
   - Retrieves the invoice PDF from the UiPath Storage Bucket.
   - Storage Bucket: `Invoice-POC`

3. **Run Agent**
   - Executes the UiPath Agent.
   - Agent entry point:
     `content/agent.json`
   - The invoice file is passed as an input argument to the Agent.

4. **Invoice Analysis**
   - The Agent analyzes the invoice document.
   - It extracts available invoice information such as:
     - Invoice Number
     - Vendor Name
     - Invoice Date
     - Total Amount
     - Tax Amount
     - Purchase Order Number
   - The Agent is instructed not to invent information that is not present in the invoice.

5. **Output Handling**
   - The Agent output is captured through the output argument.
   - The output content is logged using the **Log Message** activity.

## 🛠️ Technologies Used

- UiPath Studio
- UiPath Automation Cloud
- UiPath Agents
- UiPath Orchestrator
- UiPath Storage Buckets
- Cross-platform UiPath Workflow
- Git / GitHub

## 📂 Project Structure

```text
UiPath-Invoice-Analysis-Agent/
│
├── Main.xaml
├── project.json
├── entry-points.json
├── content/
│   └── agent.json
└── README.md
