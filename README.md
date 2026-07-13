# Asynchronous AI Contract Triage & Compliance Routing Pipeline ⚖️🤖

A production grade, event-driven Legal Operations (LegalOps) architecture engineered entirely on iPadOS. This system automates the ingestion, structural text flattening, semantic analysis, and conditional routing of commercial agreements to eliminate manual compliance bottlenecks.

---

## 🔮 System Architecture Topology

```text
[Google Drive: Event Trigger]
             ⬇️
[Google Drive: Download Binary]
             ⬇️
[PDF4me API: Character Flattening] ➔ (Converts multi-page PDF text layers to clean strings)
             ⬇️
[Make AI Toolkit: LLM Layer] ➔ (Executes 4-Target高度 Target Schema Extraction via GPT)
             ⬇️
       🔀 [ROUTER]
        /        \
[Branch 1]       [Branch 2: High-Risk Filter Condition]
    ⬇️                     ⬇️
[Airtable Ledger]     [Gmail Alert API: Instant Priority Notification]
```

---

## ⚡ Core Technical Features

*   **Deterministic Schema Extraction**: Configured a structured informational output layer to isolate highly specific commercial risk data capsules (`summary`, `key_obligations`, `governing_law`, and `red_flags`) with absolute case-sensitivity matching.
*   **Asynchronous Conditional Routing**: Integrated an infrastructure routing hub right after the AI reasoning layer. The pipeline dynamically evaluates data parameters; if a high liability trigger is detected, the filter path forks instantly to fire an alert notification.
*   **Document Character Flattening**: Solved structural data transfer constraints by leveraging a specialized PDF resource extraction layer to securely pass multi page legal paragraphs to the context window as unified string blocks.
*   **Automated Risk Dashboarding**: Automatically streams isolated text variables straight into a centralized Airtable database tracking matrix, complete with automated conditional emoji markers (`🔴` / `🟡`) for rapid legal triaging.

---

## 🛠️ Technology Stack

*   **Orchestration Engine**: Make Core
*   **AI Reasoning Layer**: OpenAI Engine (GPT Architecture)
*   **Document Processing API**: PDF4me Integration
*   **Cloud Infrastructure Storage**: Google Cloud Storage (Google Drive)
*   **Database Ledger**: Airtable Relational Base
*   **Notification Engine**: Gmail API Protocol

---

## 📂 Repository Contents

*   `README.md` - Technical system documentation and pipeline overview.
*   `blueprint.json` - The fully portable workflow blueprint export file. (Import this file directly into your Make.com workspace to instantly deploy the entire canvas infrastructure).

---

## 🚀 How to Deploy This Pipeline

1. **Import the Blueprint**: Create a new scenario in Make.com, click the three dots `...` in the bottom toolbar, select **Import Blueprint**, and upload the `blueprint.json` file from this repository.
2. **Authorize API Connections**: Link your personal Google Drive, PDF4me developer key, OpenAI account, and Airtable workspace tokens inside the respective modules.
3. **Configure Database Schema**: Ensure your target Airtable tracking table contains the exact column names matched by the interface layout: `Document name`, `Summary`, `Governing Law`, `Key obligations`, and `Compliance Red Flags`.
4. **Initialize Automation**: Turn the Make scenario scheduling toggle to **ON** for continuous, automated 24/7 contract scanning.
