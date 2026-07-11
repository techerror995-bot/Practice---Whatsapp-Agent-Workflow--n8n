# 💬 WhatsApp AI Agent — n8n Automation

An AI-powered conversational chatbot workflow built using **n8n**, **WhatsApp API**, and **Google Gemini AI**.

This system allows users to send messages through WhatsApp and receive intelligent AI-generated responses while maintaining conversation context using memory storage.

The project demonstrates the fundamentals of building AI agents, integrating Large Language Models (LLMs), and creating automated conversational workflows using n8n.

**Stack:**  
n8n · WhatsApp API · Google Gemini AI · AI Agent · Simple Memory · JavaScript


---

# 🎯 Project Overview


## Problem

Traditional chat systems require:

- Manual customer interaction
- Fixed response templates
- Limited availability
- Complex chatbot development


Users expect instant and intelligent responses without waiting for human support.


---

## Solution

This project creates an AI-powered WhatsApp assistant that:


1. Receives user messages through WhatsApp
2. Processes messages using an n8n AI Agent
3. Uses Google Gemini AI to generate responses
4. Stores conversation context using memory
5. Sends replies automatically back to users


---

# ✨ Features


## Chat Capabilities

✅ WhatsApp message receiving  
✅ AI-generated responses  
✅ Context-aware conversations  
✅ Automated replies  
✅ Real-time chatbot interaction  


## AI Agent Features

✅ Google Gemini LLM integration  
✅ Conversation memory  
✅ Prompt-based responses  
✅ Automated decision processing  


## Automation

✅ n8n workflow automation  
✅ WhatsApp API integration  
✅ End-to-end chatbot pipeline  


---

# 🗺️ System Architecture


```mermaid
flowchart TD


A["👤 WhatsApp User"]

--> B["📱 WhatsApp Trigger"]


B --> C["🤖 n8n AI Agent"]


C --> D["🧠 Google Gemini Chat Model"]


C --> E["💾 Simple Memory"]


D --> F["📝 Generate Response"]


E --> F


F --> G["📱 Send WhatsApp Message"]

```


---

# 🏗️ Workflow Implementation


# Workflow 1: WhatsApp AI Conversation Agent


## Node 1 — WhatsApp Trigger


### Purpose

Receive incoming messages from WhatsApp users.


Captured Information:


| Field | Description |
|-|-|
| Sender ID | User identifier |
| Message | User input |
| Timestamp | Message time |


Example Input:


```json
{
"sender":
"+639123456789",

"message":
"Hello, what can you do?"
}
```


---

# Node 2 — AI Agent


### Purpose

Manage conversation logic and process user requests.


The AI Agent:


- Understands user intent
- Sends prompts to Gemini
- Retrieves conversation memory
- Generates final response


Workflow:


```
User Message

      ↓

AI Agent

      ↓

Gemini Processing

      ↓

Response Generation
```


---

# Node 3 — Google Gemini Chat Model


### Purpose

Generate intelligent responses using Google's Large Language Model.


Capabilities:


- Natural language understanding
- Question answering
- Context-aware responses
- General assistance


Example Response:


```
Hello! I am your AI assistant.
How can I help you today?
```


---

# Node 4 — Simple Memory


### Purpose

Maintain conversation history between interactions.


Memory allows:


Before:


```
User:
My name is John.
```


Later:


```
AI:
Hello John!
```


The agent remembers previous messages.


---

# Node 5 — Send Message


### Purpose

Return AI-generated responses to WhatsApp users.


Output:


```
WhatsApp User

        ▲

        |

AI Generated Reply
```


---

# 📊 Conversation Flow Example


```
User:

"What is n8n?"


        ↓


AI Agent


        ↓


Google Gemini


        ↓


Response:


"n8n is a workflow automation platform
that connects APIs and applications."
```


---

# 🔐 Credentials Required


| Service | Purpose |
|-|-|
| WhatsApp API | Message communication |
| Google Gemini API | AI responses |
| n8n Instance | Workflow execution |


---

# ⚙️ Setup Guide


## 1. Configure WhatsApp API


Setup:


- WhatsApp Business API
- Webhook connection
- Authentication token


Connect credentials inside n8n.


---

## 2. Configure Google Gemini


Add Gemini credentials:


```
GOOGLE_GEMINI_API_KEY
```


Test AI response generation.


---

## 3. Import n8n Workflow


Import:


```
workflow.json
```


Configure:


- WhatsApp Trigger
- Gemini Chat Model
- Memory settings


Activate workflow.


---

# 🧪 Testing Checklist


| Test Case | Expected Result |
|-|-|
| Send WhatsApp message | Trigger activates |
| AI Agent receives message | Processing starts |
| Gemini generates response | Reply created |
| Memory enabled | Context maintained |
| WhatsApp reply sent | User receives response |


---

# 📁 Repository Structure


```
Practice-WhatsApp-Agent-Workflow/

│
├── README.md
│
├── workflow.json
│
└── screenshots/
    │
    ├── workflow.png
    ├── whatsapp-trigger.png
    ├── ai-agent.png
    ├── gemini-chat-model.png
    ├── simple-memory.png
    ├── send-message.png
    └── execution-result.png
```


---

# 📸 Screenshots


Recommended screenshots:


- Complete n8n workflow
- WhatsApp Trigger
- AI Agent configuration
- Gemini Chat Model
- Memory configuration
- Generated response
- WhatsApp message result
- Workflow execution


---

# 🚀 Future Improvements


| Feature | Implementation |
|-|-|
| Database Memory | PostgreSQL/Redis storage |
| Voice Messages | Speech-to-text integration |
| Image Understanding | Multimodal AI |
| Document Processing | File analysis |
| CRM Integration | Customer management |
| Human Handoff | Transfer to agents |
| Analytics Dashboard | Conversation tracking |
| Authentication | User verification |


---

# 🎓 Skills Applied


## Automation

- n8n Workflow Automation
- Event-driven chatbot systems
- API integration


## Artificial Intelligence

- Google Gemini AI
- AI Agent Development
- Prompt Engineering
- Conversation Memory


## APIs

- WhatsApp API
- LLM API Integration


## Programming

- Workflow logic
- Data processing
- AI automation design


---

# 📚 Learning Objectives


This project demonstrates:


- Building AI-powered chatbot systems
- Integrating LLMs into automation workflows
- Creating conversational AI agents
- Managing chatbot memory
- Designing real-time messaging automation


---

# 🙌 Acknowledgements


- n8n
- Google Gemini AI
- WhatsApp API


---

# 👨‍💻 Author


**Belio C. Sinangote**

BS Information Technology Student  
Cebu Technological University (CTU)


GitHub:

https://github.com/belioautomation


This project is part of my **30-Day n8n Automation Portfolio**, showcasing AI-powered workflow automation using n8n, Google Gemini AI, APIs, and conversational agents.


---

# 📄 License


MIT License
