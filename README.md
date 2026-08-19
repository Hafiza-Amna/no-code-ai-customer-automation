# No-Code AI Customer Message Automation

> **Week 5 — Generative AI & Prompt Engineering**  
> No-Code AI Automation — Connect AI to a Real Workflow

---

## Project Overview

This project is a no-code AI automation pipeline built with **n8n** and **Google Sheets**. It automatically analyzes incoming customer messages, classifies them into a relevant category, and generates a concise AI-powered summary — all without writing a single line of application code.

The goal is to demonstrate how Generative AI and prompt engineering can be embedded directly into business workflows to reduce manual effort and accelerate response times.

---

## Problem Statement

Customer support teams often receive a high volume of messages every day. Manually reading, categorizing, and summarizing each message is:

- **Time-consuming** — agents spend valuable time on repetitive triage tasks.
- **Inconsistent** — different people may categorize the same message differently.
- **Slow to scale** — as volume grows, manual processing becomes a bottleneck.

Without automation, critical issues (e.g., refund requests, damaged goods) can go unnoticed or be misrouted, leading to poor customer experience.

---

## Solution

By connecting **Google Sheets** to an **AI Agent** via **n8n**, this workflow automates the entire triage process:

1. A new customer message is entered into a Google Sheet.
2. n8n detects the new row automatically via a trigger.
3. The AI Agent reads the message and applies prompt engineering to generate:
   - A **Category** (e.g., Replacement, Refund, Complaint)
   - A short **AI Summary** of the customer's issue
4. The results are written back into the same Google Sheet.

This eliminates manual reading and categorization — the AI handles it instantly and consistently.

---

## Workflow

```
Google Sheets Trigger
        ↓
Customer Data (raw message from the new row)
        ↓
AI Agent (analyzes message using a structured prompt)
        ↓
Category + AI Summary (generated output)
        ↓
Google Sheets (results written back to the sheet)
```

### Step-by-Step Explanation

| Step | Node | Description |
|------|------|-------------|
| 1 | **Google Sheets Trigger** | Monitors the Google Sheet for new rows. When a new customer message is added, the workflow is triggered automatically. |
| 2 | **Customer Data** | Extracts the customer message text from the newly added row for processing. |
| 3 | **AI Agent** | Sends the customer message to a Generative AI model with a carefully engineered prompt. The AI returns a category and a one-sentence summary. |
| 4 | **Google Sheets** | Writes the AI-generated Category and AI Summary back into the corresponding row of the Google Sheet. |

---

## Technologies Used

| Technology | Role |
|---|---|
| **n8n** | No-code workflow automation platform that orchestrates all steps |
| **Google Sheets** | Used as both the input source (customer messages) and output destination (results) |
| **AI Agent** | n8n's built-in AI Agent node that interfaces with a Generative AI model |
| **Generative AI** | Powers the natural language understanding and text generation |
| **Prompt Engineering** | Structured prompts guide the AI to produce consistent, accurate categories and summaries |
| **No-Code Automation** | The entire workflow is built visually — no custom application code required |

---

## AI Processing

When the AI Agent node receives the customer message, it uses a structured prompt to instruct the model to return exactly two pieces of information:

- **Category** — A short label that classifies the type of issue (e.g., `Replacement`, `Refund`, `Complaint`, `Inquiry`).
- **AI Summary** — A single concise sentence describing what the customer wants and why.

Prompt engineering ensures the AI output is consistent and structured, making it easy to parse and write back to Google Sheets.

---

## Test Cases

The following test cases were used to validate the workflow:

| # | Customer Message | Category | AI Summary |
|---|---|---|---|
| 1 | "My order arrived damaged and I want a replacement." | Replacement | Customer wants a replacement because the order arrived damaged. |
| 2 | "I received the wrong product in my order. Please arrange a replacement as soon as possible." | Replacement | Customer received the wrong product and requests a replacement. |
| 3 | "I was charged twice for the same order. Please check and refund the extra payment." | Refund | Customer was charged twice for the same order and requests a refund of the extra payment. |

---

## Results

The workflow successfully processes customer messages end-to-end. Upon adding a new message to the Google Sheet:

- The AI Agent correctly identifies the **category** of the issue.
- A concise and accurate **AI summary** is generated.
- Both results are automatically written back to Google Sheets within seconds.

The three test cases above all produced accurate categories and summaries, confirming that the prompt engineering approach is effective for this use case.

---

## Setup Instructions

Follow these steps to run this workflow in your own n8n instance:

### Prerequisites

- An active [n8n](https://n8n.io/) instance (cloud or self-hosted)
- A Google account with access to Google Sheets
- An AI provider API key (e.g., OpenAI, Google Gemini, or another supported model)

### Steps

1. **Import the Workflow**
   - Open your n8n instance.
   - Go to **Workflows → Import from File**.
   - Upload `workflow/workflow.json` from this repository.

2. **Connect Google Sheets**
   - In n8n, go to **Credentials → Add Credential → Google Sheets OAuth2 API**.
   - Follow the OAuth flow to connect your Google account.
   - Update the Google Sheets Trigger node and the output Google Sheets node to point to your own spreadsheet.

3. **Connect your AI Credential**
   - Go to **Credentials → Add Credential** and select your AI provider (e.g., OpenAI API).
   - Enter your API key.
   - Update the AI Agent node to use the new credential.

4. **Configure the Google Sheet**
   - Create a Google Sheet with at least the following columns:
     - `Customer Message` — where you will paste incoming messages
     - `Category` — where the AI output will be written
     - `AI Summary` — where the AI summary will be written

5. **Activate the Workflow**
   - Toggle the workflow to **Active** in n8n.
   - Add a new customer message to your Google Sheet.
   - The workflow will trigger automatically and populate the Category and AI Summary columns.

> **Security Note:** Never commit your Google credentials, API keys, OAuth tokens, or any secrets to this repository.

---

## Project Structure

```
no-code-ai-customer-automation/
│
├── README.md                   # Project documentation (this file)
│
├── workflow/
│   └── workflow.json           # Exported n8n workflow (import this into n8n)
│
├── screenshots/
│   ├── workflow.png            # Screenshot of the n8n workflow canvas
│   ├── google-sheet.png        # Screenshot of the Google Sheet with results
│   └── ai-output.png           # Screenshot of AI-generated output
│
└── demo/
    └── demo-video-link.txt     # Link to the LinkedIn demo video
```

---

## Demo Video

▶️ [Demo Video](YOUR_LINK_HERE)

---

## Assignment Information

- **Course:** Generative AI & Prompt Engineering
- **Week:** 5
- **Assignment:** No-Code AI Automation — Connect AI to a Real Workflow

---

## Author

**Hafiza Amna Naseem**

---

*This project was built as part of a structured learning program on Generative AI and No-Code Automation.*
