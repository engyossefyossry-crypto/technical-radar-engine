# Technical Radar: Multi-Source Ingestion & Agentic Deep-Dive Engine

[![n8n](https://img.shields.io/badge/Automation-n8n-FF6C37?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![JavaScript](https://img.shields.io/badge/Logic-JavaScript%20ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![LLM Orchestration](https://img.shields.io/badge/AI-OpenRouter%20%2F%20Groq-007ACC?style=for-the-badge&logo=openai&logoColor=white)](https://openrouter.ai/)

An asynchronous, production-ready backend automation framework built on **n8n** that serves as an autonomous technical radar. The system continuously polls, ingests, and normalizes unstructured data across disparate developer platforms (Reddit and GitHub API architectures), utilizing an isolated agentic subworkflow to perform localized deep-dives, structural JSON extraction, and severity analyses.

---

## 🏗️ System Architecture Overview

The system splits operational responsibility across two decoupled layers to protect state execution, isolate runtime contexts, and handle API rate-limiting gracefully:

```
[ Developer Input / Poller Trigger ]
                 │
                 ▼
 ┌──────────────────────────────┐
 │ Multi-Source Ingestion Core  │ ◄─── (Main Orchestrator)
 └───────────────┬──────────────┘
                 │
        Executes via Payload
                 ▼
 ┌──────────────────────────────┐
 │  Deep-Dive Subworkflow Tool  │ ◄─── (Isolated Worker Node)
 └───────────────┬──────────────┘
                 │
      ┌──────────┴──────────┐
      ▼                     ▼
┌───────────┐         ┌───────────┐
│Reddit API │         │GitHub API │
└─────┬─────┘         └─────┬─────┘
      │                     │
      └──────────┬──────────┘
                 ▼
 ┌──────────────────────────────┐
 │   Data Normalization Layer   │ (JS Custom Code Node)
 └───────────────┬──────────────┘
                 │
                 ▼
 ┌──────────────────────────────┐
 │    OpenRouter LLM Analyst    │ (Defensive Regex Cleansing)
 └───────────────┬──────────────┘
                 │
                 ▼
    [ Structured Output / Logs ]
```

### 1. Main Core Orchestrator (`multi-source-ingestion-engine.json`)
Acts as the central router and user-facing delivery system. It listens for incoming triggers, structures conversational intent, manages runtime pacing, and dynamically delegates deeper context inspection to dedicated subworkflow tools.
* **Token Streaming Split Layer:** Uses an explicit `|||` delimiter token pattern within the LLM prompt to split heavy descriptive responses into smaller paragraph streams, optimized for processing interactive user-interface text deliveries without frontend thread lockups.

### 2. Deep-Dive Subworkflow Worker (`deep-dive-subworkflow-tool.json`)
An isolated worker designed to accept parametric invocation. It takes structured metadata from the main core, triggers target scrapers or native endpoints for Reddit or GitHub, processes raw JSON data arrays, and executes defensive semantic extractions.

---

## 🛠️ Advanced Engineering Highlights

Building a resilient multi-source pipeline requires overcoming structural runtime limits in automated engines. This project implements specific defensive engineering patterns to handle these failures:

### 1. Eliminating the Multi-Input Stalling Trap
* **The Problem:** Standard multi-input `Merge` nodes wait for all upstream branches to deliver data before executing. When routed behind a conditional `Switch` logic block, one branch remains intentionally empty, causing the workflow to stall infinitely.
* **The Fix:** Replaced the conditional multi-input architecture with a singular, unified input **JavaScript Code Node** acting as an asynchronous collection bucket. By treating incoming exclusive data arrays as an open-ended payload stream, the workflow processes active paths immediately while naturally dropping idle routes.

### 2. Payload Structure Normalization
The engine accepts raw data layers with completely mismatched properties (e.g., Reddit's `selftext`/`permalink` vs. GitHub's `description`/`html_url`). Custom JavaScript normalization safely structures these objects down to a singular corporate schema before reaching the AI model:

```javascript
// Example extract from the normalization matrix
if (data.subreddit || data.selftext !== undefined) {
  normalizedItems.push({
    json: {
      platform: "Reddit",
      title: data.title || "Untitled Thread",
      summary: data.selftext || data.body || "No content.",
      link: data.url || `https://reddit.com${data.permalink}`
    }
  });
} else {
  normalizedItems.push({
    json: {
      platform: "GitHub",
      title: data.name || data.full_name || "Untitled Repo",
      summary: data.description || "No description provided.",
      link: data.html_url || ""
    }
  });
}
```

### 3. Defensive Free-Tier LLM JSON Parsing
* **The Problem:** Free-tier conversational models (like `llama-3.3-70b-instruct`) frequently violate schema structures by injecting markdown text wrappers (e.g., ` ```json ... ``` `) into the payload response, which instantly crashes standard system structured-output parsers.
* **The Fix:** Eliminated the native LangChain layout structured parser and implemented a post-processing **Regex Cleansing Node** right after the AI execution block. The code programmatically strips string filler, extracts valid array boundaries, and parses cleanly via safe `try/catch` wrappers to guarantee workflow completion.

---

## 🚀 Installation & Deployment

### Prerequisites
* A running instance of **n8n** (Cloud or self-hosted via Docker/NPM)
* Active API Credentials for:
  * **Groq API** (Main orchestrator processing)
  * **OpenRouter API** (Worker analytics processing)

### Import Instructions
1. Download the JSON blueprint files from the `workflows/` directory of this repository.
2. Open your n8n dashboard.
3. Create a **New Workflow**, click the top-right menu icon, select **Import from File**, and upload `multi-source-ingestion-engine.json`.
4. Repeat the step for `deep-dive-subworkflow-tool.json`.
5. Ensure the subworkflow node inside the Main Core points directly to your newly imported deep-dive subworkflow tool ID.

---

## 📊 Environment Data Specifications

The normalization layer guarantees downstream systems receive data matching this unified schema:

| Property Name | Type | Description | Fallback Value |
| :--- | :--- | :--- | :--- |
| `platform` | `String` | Source identification network (`Reddit` \| `GitHub`) | Mandatory |
| `title` | `String` | Header of the thread, repository, or track item | `"Untitled Item"` |
| `summary` | `String` | Main body text, repository description, or issue content | `"No description available."` |
| `link` | `String` | Direct fully qualified hyperlink to source page | `""` |

---

## 📜 License
This project is open-source and available under the **MIT License**. Feel free to fork, optimize, and scale it for your own automations.
