# 🤖 Automated Alert Enrichment & Triage Agent (Agentic SOC Prototype)

## 📖 Overview
This project is a Python-based Agentic SOC prototype designed to simulate a **SOAR (Security Orchestration, Automation, and Response)** playbook. It automatically enriches raw IP alerts using Threat Intelligence (AbuseIPDB) and applies agentic triage logic to reduce manual Tier 1 analyst workload.

## 🎯 The Problem
In a real-world SOC, Tier 1 analysts suffer from "alert fatigue" due to the high volume of repetitive, low-fidelity alerts. Manually querying threat intel for every firewall block is slow and unsustainable.

## 💡 The Solution
This agent automates the initial triage process:
1. **Enrichment:** Queries the AbuseIPDB API to gather context (Abuse Confidence Score, Geolocation, Domain).
2. **Agentic Triage:** Applies predefined SOAR rules to classify severity (Low, Medium, Critical).
3. **Automated Action:** Auto-closes benign alerts and escalates malicious IPs, simulating real-world incident response workflows.

## ⚙️ Key Features
- **Secure API Handling:** Uses environment variables to prevent hardcoded secrets.
- **Batch Processing:** Capable of ingesting and processing queues of alerts from a simulated SIEM.
- **Structured Reporting:** Outputs standardized JSON reports for easy integration with ticketing systems (e.g., Jira, ServiceNow).

## 📸 Demo & Outputs

![Single Alert Triage]
<details>
<summary><b>Single Alert Triage</b> — <i>Example of the agent auto-closing a low-risk alert</i></summary>
<br>
<img width="666" height="167" alt="single_triage" src="https://github.com/user-attachments/assets/c2c0e01d-6528-4423-9ed6-b2fff4c1fd78" />
</details>

*Example of the agent auto-closing a low-risk alert.*

![Batch Processing Summary]
<details>
<summary><b>Batch Processing Summary</b> — <i>Example of the agent processing a SIEM alert queue and separating critical threats from noise</i></summary>
<br>
<img width="642" height="236" alt="batch_summary" src="https://github.com/user-attachments/assets/2c44bbfe-7975-4116-9b6b-fef9da0fd9b1" />
</details>

*Example of the agent processing a SIEM alert queue and separating critical threats from noise.*

## 🚀 How to Run
1. Open the notebook in [Google Colab](https://colab.research.google.com/drive/17cGBO-bfiR_lKV1QujwpThyra2_VAXeu?usp=sharing).
2. Run the cells sequentially.
3. Input your free AbuseIPDB API key when prompted.

## 🛠️ Tech Stack
- **Language:** Python
- **APIs:** AbuseIPDB (Threat Intelligence)
- **Environment:** Google Colab
