# 💬 WhatsApp AI Agent Workflow using n8n

A practice AI chatbot workflow built with **n8n**, **WhatsApp**, and **Google Gemini AI**. This project enables users to send messages through WhatsApp and receive AI-generated responses powered by Google Gemini, while maintaining conversation context using built-in memory.

Developed as part of my **30-Day n8n Automation Portfolio**, this workflow demonstrates the fundamentals of building AI-powered conversational agents with n8n.

---

# 📌 Features

* 💬 Receives messages through WhatsApp
* 🤖 AI-powered conversations using Google Gemini
* 🧠 Maintains conversation memory
* ⚡ Fully automated chatbot workflow
* 🔄 Supports contextual conversations
* 🛠 Beginner-friendly AI agent implementation

---

# 🛠 Technologies Used

* n8n
* WhatsApp Trigger
* AI Agent
* Google Gemini Chat Model
* Simple Memory
* WhatsApp API

---

# 📂 Workflow

```text
WhatsApp Trigger
        │
        ▼
     AI Agent
     /      \
    ▼        ▼
Google Gemini
Chat Model
    │
    ▼
Simple Memory
    │
    ▼
Send Message
```

---

# ⚙ Workflow Explanation

## 1. WhatsApp Trigger

Receives incoming messages from WhatsApp users.

**Captured Information**

* Sender
* Message
* Timestamp

---

## 2. AI Agent

Processes user messages and manages the conversation flow before generating a response.

---

## 3. Google Gemini Chat Model

Generates intelligent and context-aware responses based on the user's message.

---

## 4. Simple Memory

Stores conversation history to maintain context across multiple interactions.

---

## 5. Send Message

Returns the AI-generated response to the user through WhatsApp.

---

# 📁 Repository Structure

```text
Practice-WhatsApp-Agent-Workflow/
│
├── README.md
├── workflow.json
│
└── screenshots/
    ├── workflow.png
    ├── whatsapp-trigger.png
    ├── ai-agent.png
    ├── gemini-chat-model.png
    ├── simple-memory.png
    ├── send-message.png
    └── workflow-execution.png
```

---

# 📷 Screenshots

Include the following screenshots:

* Complete Workflow
* WhatsApp Trigger
* AI Agent
* Google Gemini Chat Model
* Simple Memory
* Send Message
* Workflow Execution

---

# 🎯 Learning Objectives

This project demonstrates:

* WhatsApp Automation
* AI Agent Development
* Google Gemini Integration
* Conversation Memory
* AI Chatbot Workflows
* Prompt-Based Conversations
* n8n Workflow Automation

---

# 🚀 Possible Improvements

* Database-backed memory
* Voice message support
* Multi-language conversations
* Image and document understanding
* Webhook authentication
* Integration with CRM systems
* Human handoff support
* Analytics dashboard

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 🙌 Acknowledgements

* n8n
* Google Gemini AI
* WhatsApp API

---

# 👨‍💻 Author

**Belio C. Sinangote**

BS Information Technology Student
Cebu Technological University (CTU)

GitHub: https://github.com/belioautomation

This project is part of my **30-Day n8n Automation Portfolio**, showcasing practical AI-powered workflow automation using n8n and Google Gemini.
