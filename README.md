# 💬 WhatsApp AI Agent — n8n Automation

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-blue)
![WhatsApp](https://img.shields.io/badge/API-WhatsApp-green)
![License](https://img.shields.io/badge/license-MIT-green)

An AI-powered conversational chatbot workflow built using **n8n**, **WhatsApp API**, and **Google Gemini AI**.

This system allows users to communicate through WhatsApp and receive intelligent AI-generated responses while maintaining conversation context through memory storage.

The workflow demonstrates how to build AI agents, integrate Large Language Models (LLMs), manage conversation history, and create real-time automated messaging systems using n8n.

**Stack:**  
n8n · WhatsApp API · Google Gemini AI · AI Agent · Simple Memory · JavaScript · LLM Automation


---

# 🎯 Project Overview


## Problem

Traditional chatbot systems often require:


- Manual customer interaction
- Predefined response templates
- Limited conversational ability
- Complex chatbot development
- No memory between conversations


Users expect instant, intelligent, and personalized responses without waiting for human assistance.


Common chatbot limitations:


- Cannot understand complex questions
- Lack conversation history
- Require constant manual updates
- Limited availability


---

## Solution

This project creates an AI-powered WhatsApp assistant that automatically:


1. Receives user messages through WhatsApp
2. Sends messages to an n8n AI Agent
3. Processes requests using Google Gemini AI
4. Maintains conversation history using memory
5. Generates intelligent responses
6. Sends replies back through WhatsApp


The workflow acts as a conversational AI assistant capable of handling real-time interactions with contextual understanding.


---

# ✨ Features


## Chat Capabilities

✅ WhatsApp message receiving  
✅ AI-generated responses  
✅ Real-time conversations  
✅ Context-aware replies  
✅ Automated user interaction  


## Artificial Intelligence

✅ Google Gemini LLM integration  
✅ AI Agent workflow  
✅ Natural language understanding  
✅ Prompt-based reasoning  
✅ Conversation memory  


## Automation

✅ n8n workflow automation  
✅ WhatsApp API integration  
✅ Automated response pipeline  
✅ Event-driven chatbot system  


## Memory Management

✅ Conversation history storage  
✅ Context preservation  
✅ Multi-message understanding  
✅ Personalized responses  


---

# 🗺️ System Architecture


```mermaid
flowchart TD


A["👤 WhatsApp User"]

--> B["📱 WhatsApp Trigger"]


B --> C["🤖 n8n AI Agent"]


C --> D["🧠 Google Gemini Chat Model"]


C --> E["💾 Simple Memory"]


D --> F["📝 Response Generation"]


E --> F


F --> G["📱 WhatsApp Send Message"]

````

---

# 🏗️ Workflow Implementation

# Workflow 1: WhatsApp AI Conversation Agent

## Node 1 — WhatsApp Trigger

### Purpose

Receive incoming WhatsApp messages and start the AI conversation workflow.

Captured Information:

| Field     | Description            |
| --------- | ---------------------- |
| Sender ID | User identifier        |
| Message   | User input             |
| Timestamp | Message time           |
| Chat ID   | Conversation reference |

Example Input:

```json
{
"sender":
"+639123456789",

"message":
"Hello, what can you do?",

"timestamp":
"2026-07-11"
}
```

---

# Node 2 — AI Agent

### Purpose

Control the conversation workflow and manage AI decision processing.

The AI Agent:

* Understands user intent
* Sends prompts to Gemini
* Uses memory context
* Generates final responses
* Controls conversation flow

Processing:

```text
User Message

        ↓

AI Agent

        ↓

Gemini Analysis

        ↓

Response Generation
```

---

# Node 3 — Google Gemini Chat Model

### Purpose

Generate intelligent responses using Google's Large Language Model.

Capabilities:

* Natural language understanding
* Question answering
* Context-aware conversations
* Reasoning
* Content generation

Example Response:

```text
User:

What is n8n?


AI:

n8n is a workflow automation platform
that connects applications, APIs,
and services without requiring
complex coding.
```

---

# Node 4 — Simple Memory

### Purpose

Store previous conversation history to maintain context.

Without Memory:

```text
User:

My name is John.


Later:


AI:

I don't know your name.
```

With Memory:

```text
User:

My name is John.


Later:


AI:

Hello John!
How can I help you today?
```

Memory allows the AI Agent to maintain a continuous conversation experience.

---

# Node 5 — Send WhatsApp Message

### Purpose

Return the AI-generated response back to the user.

Output Flow:

```text
AI Generated Response

          ↓

WhatsApp API

          ↓

User Receives Message
```

Example:

```text
User:

Explain automation


AI:

Automation is the process of
using technology to perform tasks
automatically with minimal human input.
```

---

# 📊 Conversation Flow Example

```text
User:

"What is n8n?"


        ↓


WhatsApp Trigger


        ↓


AI Agent


        ↓


Google Gemini AI


        ↓


Memory Context


        ↓


Response:


"n8n is a workflow automation platform
used to connect APIs and applications."
```

---

# 🔐 Credentials Required

| Service           | Purpose                |
| ----------------- | ---------------------- |
| WhatsApp API      | Message communication  |
| Google Gemini API | AI response generation |
| n8n Instance      | Workflow execution     |

---

# ⚙️ Setup Guide

## 1. Configure WhatsApp API

Required:

```text
WhatsApp Business API

Webhook Configuration

Authentication Token
```

Connect WhatsApp credentials inside n8n.

Test incoming messages.

---

## 2. Configure Google Gemini AI

Add Gemini credentials:

```text
GOOGLE_GEMINI_API_KEY
```

Test AI response generation.

---

## 3. Configure AI Agent

Setup:

```text
AI Agent

↓

Gemini Chat Model

↓

Simple Memory
```

Configure system prompts and conversation behavior.

---

## 4. Configure Memory

Enable:

```text
Simple Memory
```

Configure:

* Session ID
* Conversation storage
* Context retention

---

## 5. Import Workflow

Import:

```text
workflow.json
```

Configure:

* WhatsApp Trigger
* Gemini credentials
* Memory settings
* Send Message node

Activate workflow.

---

# 🧪 Testing Checklist

| Test Case                  | Expected Result        |
| -------------------------- | ---------------------- |
| Send WhatsApp message      | Workflow starts        |
| Trigger receives message   | User data captured     |
| AI Agent processes request | Response generated     |
| Gemini creates answer      | AI output returned     |
| Memory enabled             | Context maintained     |
| WhatsApp reply sent        | User receives response |

---

# 📁 Repository Structure

```text
WhatsApp-AI-Agent-n8n/

│
├── README.md
│
├── workflow.json
│
├── screenshots/
│   │
│   ├── workflow.png
│   ├── whatsapp-trigger.png
│   ├── ai-agent.png
│   ├── gemini-chat-model.png
│   ├── simple-memory.png
│   ├── send-message.png
│   └── execution-result.png
│
└── assets/
    │
    └── sample-conversation.json
```

---

# 📸 Screenshots

Recommended screenshots:

* Complete n8n workflow
* WhatsApp Trigger configuration
* AI Agent setup
* Gemini Chat Model connection
* Memory configuration
* Generated AI response
* WhatsApp message result
* Workflow execution output

---

# 🚀 Future Improvements

| Feature             | Implementation                        |
| ------------------- | ------------------------------------- |
| Database Memory     | PostgreSQL/Redis conversation storage |
| Voice Messages      | Speech-to-text integration            |
| Image Understanding | Multimodal AI processing              |
| Document Analysis   | PDF/file understanding                |
| CRM Integration     | Customer management system            |
| Human Handoff       | Transfer to support agents            |
| Analytics Dashboard | Conversation insights                 |
| User Authentication | Secure user verification              |
| Multiple Agents     | Specialized AI assistants             |

---

# 🎓 Skills Applied

## Automation

* n8n Workflow Automation
* Event-driven chatbot systems
* API integration
* Messaging automation

## Artificial Intelligence

* Google Gemini AI
* AI Agent Development
* Prompt Engineering
* Large Language Models
* Conversation Memory

## APIs

* WhatsApp API
* LLM API Integration

## Programming

* Workflow logic
* Data processing
* AI automation design
* JSON handling

## Business Automation

* Customer communication automation
* AI assistant development
* Conversational workflow systems

---

# 📚 Learning Objectives

This project demonstrates:

* Building AI-powered chatbot systems
* Integrating LLMs into automation workflows
* Creating conversational AI agents
* Managing chatbot memory and context
* Designing real-time messaging automation
* Developing practical AI assistant solutions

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

GitHub:

[https://github.com/belioautomation](https://github.com/belioautomation)

This project is part of my **30-Day n8n Automation Portfolio**, showcasing AI-powered workflow automation using **n8n, Google Gemini AI, APIs, and conversational AI agents**.

---

# 📄 License

MIT License

```
```
