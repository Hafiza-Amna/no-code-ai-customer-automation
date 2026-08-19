# 🤖 No-Code AI Customer Message Automation

> An intelligent, no-code automation that analyzes incoming customer messages using an AI Agent, generates a category and concise summary, and stores the results back into Google Sheets — all without writing a single line of code.

---

## 📌 Project Overview

This project demonstrates a fully automated customer message processing pipeline built using **n8n** and **Google Sheets**. Whenever a new customer message is added to a Google Sheet, the workflow automatically triggers an AI Agent powered by **Groq** that reads the message, classifies it into a relevant category, and produces a clear, concise summary. The output is then written back to Google Sheets for easy tracking and review.

---

## ❗ Problem Statement

Customer support teams receive a high volume of messages daily. Manually reading, categorizing, and summarizing each message is:

- **Time-consuming** — agents spend hours triaging repetitive messages
- **Inconsistent** — human categorization varies by individual
- **Unscalable** — volume grows faster than team capacity

There is a clear need for an automated, intelligent system that can handle this triage instantly and accurately.

---

## ✅ Solution

A no-code AI automation workflow built with **n8n** that:

1. **Triggers automatically** when a new row is added to Google Sheets
2. **Passes the customer message** to an AI Agent
3. **Generates a category and a concise summary** using Generative AI
4. **Writes the results back** to Google Sheets instantly

No server setup, no manual intervention, no code.

---

## ⚙️ How It Works

| Step | Node | Description |
|------|------|-------------|
| 1 | **Google Sheets Trigger** | Detects when a new row (`rowAdded` event) is added to the sheet |
| 2 | **AI Agent** | Receives the customer message and processes it using an LLM |
| 3 | **Groq Chat Model** | The underlying language model (Groq) powering the AI Agent |
| 4 | **Append Row in Sheet** | Temporarily stores the AI output |
| 5 | **Edit Fields** | Formats and structures the category and summary data |
| 6 | **Append Row in Sheet1** | Writes the final results back to Google Sheets |

---

## 🔄 Workflow

```
Google Sheets Trigger  (rowAdded)
         │
         ▼
     AI Agent  ◄──── Groq Chat Model
         │
         ▼
  Append Row in Sheet
         │
         ▼
    Edit Fields
         │
         ▼
 Append Row in Sheet1
```

The workflow processes **3 customer messages** end-to-end in a single execution run, as shown in the n8n execution logs (3 items at each node).

---

## 🛠️ Technologies Used

| Technology | Role |
|------------|------|
| **n8n** | No-code workflow automation platform |
| **Google Sheets** | Data input (customer messages) and output (results) |
| **AI Agent (n8n)** | Orchestrates the AI processing step |
| **Groq Chat Model** | Large Language Model for category and summary generation |
| **Generative AI** | Core AI capability for text understanding and generation |
| **Prompt Engineering** | Crafted prompts to extract category and summary reliably |
| **No-Code Automation** | End-to-end pipeline with zero custom code |

---

## 🧠 AI Processing

The AI Agent uses a carefully crafted prompt to:

- **Understand** the customer's message and intent
- **Classify** the message into a relevant category (e.g., `Refund`, `Replacement`)
- **Summarize** the message into one clear, actionable sentence

The prompt is engineered to return consistent, structured outputs that can be directly written back to Google Sheets.

---

## 🧪 Test Cases

The workflow was validated against the following real customer messages:

### Test Case 1 — Damaged Order

| Field | Value |
|-------|-------|
| **Message** | *"My order arrived damaged and I want a replacement."* |
| **Category** | `Replacement` |
| **AI Summary** | *"Customer wants a replacement because the order arrived damaged."* |

---

### Test Case 2 — Wrong Product

| Field | Value |
|-------|-------|
| **Message** | *"I received the wrong product in my order. Please arrange a replacement as soon as possible."* |
| **Category** | `Replacement` |
| **AI Summary** | *"Customer received the wrong product and requests a replacement."* |

---

### Test Case 3 — Double Charge

| Field | Value |
|-------|-------|
| **Message** | *"I was charged twice for the same order. Please check and refund the extra payment."* |
| **Category** | `Refund` |
| **AI Summary** | *"Customer was charged twice for the same order and requests a refund of the extra payment."* |

---

## 📊 Results

All 3 test messages were processed successfully in a single workflow execution:

- ✅ Categories correctly identified (`Replacement` × 2, `Refund` × 1)
- ✅ AI summaries are concise, accurate, and actionable
- ✅ Results written back to Google Sheets automatically
- ✅ 3 items processed at every node (confirmed in n8n execution logs)

---

## 📸 Screenshots

### n8n Workflow
![n8n Workflow](screenshots/workflow.png)

### Google Sheets
![Google Sheets](screenshots/google-sheet.png)

### AI Output
![AI Output](screenshots/ai-output.png)

---

## 🎥 Demo Video

[🎥 Watch the Demo Video on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7495796650049765377/)

---

## 📁 Project Structure

```
no-code-ai-customer-automation/
│
├── README.md                      # Project documentation (this file)
│
├── workflow/
│   └── workflow.json              # Exported n8n workflow (import to reproduce)
│
├── screenshots/
│   ├── workflow.png               # n8n workflow canvas screenshot
│   ├── google-sheet.png           # Google Sheets input/output screenshot
│   └── ai-output.png             # AI-generated category & summary screenshot
│
└── demo/
    └── demo-video-link.txt        # Link to the LinkedIn demo video
```

---

## 🚀 Setup Instructions

Follow these steps to reproduce the workflow in your own n8n instance:

### Prerequisites

- An [n8n](https://n8n.io/) account (cloud or self-hosted)
- A **Google account** with access to Google Sheets
- A **Groq API key** (free tier available at [groq.com](https://groq.com))

### Steps

1. **Clone or download this repository**
   ```bash
   git clone https://github.com/your-username/no-code-ai-customer-automation.git
   ```

2. **Import the workflow into n8n**
   - Open your n8n instance
   - Go to **Workflows → Import from File**
   - Select `workflow/workflow.json`

3. **Configure Google Sheets credentials**
   - In n8n, go to **Credentials → Add Credential → Google Sheets OAuth2**
   - Follow the OAuth flow to connect your Google account
   - Update the trigger and output nodes to point to your Google Sheet

4. **Configure Groq credentials**
   - In n8n, go to **Credentials → Add Credential → Groq**
   - Enter your Groq API key
   - Assign the credential to the **Groq Chat Model** node

5. **Set up your Google Sheet**
   - Create a sheet with at least a **Customer Message** column
   - Add a few test messages to trigger the workflow

6. **Activate the workflow**
   - Toggle the workflow to **Active** in n8n
   - Add a new row to your Google Sheet and watch the automation run

> ⚠️ **Security Note:** Never commit API keys, OAuth tokens, or credentials to this repository. Use n8n's built-in credential manager to store sensitive information securely.

---

## 📋 Assignment Information

This project was completed as part of an assignment demonstrating practical skills in:

- No-code workflow automation using n8n
- AI Agent design and orchestration
- Prompt engineering for structured AI output
- Integration of Google Sheets as a data layer
- End-to-end automation pipeline design

---

## 👩‍💻 Author

**Hafiza Amna Naseem**

- 🔗 [LinkedIn Demo Post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7495796650049765377/)

---

*Built with ❤️ using n8n, Google Sheets, and Generative AI — zero code required.*
