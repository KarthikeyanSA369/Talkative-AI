# <img width="1984" height="793" alt="Talkative GPT Gradient Chatbot Logo" src="https://github.com/user-attachments/assets/42bf1851-b8da-4513-83ad-a39b96845cd7" />『Talkative GPT』
<img width="80" height="80" alt="Talkative GPT Chatbot Logo" src="https://github.com/user-attachments/assets/a850edd3-1cd0-41e8-a906-21f6860eca6e" />

### Your Personal AI Assistant on Telegram

Talkative GPT is an AI-powered Telegram chatbot built using **n8n workflow automation and Groq LLM**. It automatically receives Telegram messages, processes them using an AI model, and sends intelligent responses back to users.

The project demonstrates how workflow automation, APIs, webhooks, and Large Language Models can work together to build an automated AI assistant.

## 🚀 Project Overview

Talkative GPT transforms a Telegram bot into a conversational AI assistant that can answer questions, explain technical concepts, assist with programming, and support everyday learning.

## ✨ Features

- 💬 Real-time Telegram message handling.
- 🤖 AI-powered conversational responses.
- ⚡ Automated workflow execution using n8n.
- 🧠 LLM integration using Groq.
- 🔗 Telegram Bot API integration.
- 🌐 Webhook-based communication using HTTPS.
- 📚 Supports programming and general knowledge questions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Telegram Bot API | Chat interface |
| Groq | LLM inference |
| AI Agent | AI response generation |
| ngrok | Local HTTPS tunnelling |

## 🏗️ Workflow Architecture

```text
       Telegram User
             |
             v
       Telegram Bot
             |
             v
      Telegram Trigger
             |
             v
          AI Agent
             |
             v
       Groq Chat Model
             |
             v
    Generate AI Response
             |
             v
    Telegram Send Message
             |
             v
       User Receives Reply
```

## ⚙️ How It Works

1. A user sends a message to the Talkative GPT Telegram bot.
2. Telegram Trigger receives the incoming message.
3. n8n passes the message to the AI Agent.
4. The Groq Chat Model processes the user's query.
5. The AI Agent generates a response.
6. n8n sends the response back through Telegram.

## 🔧 Setup and Configuration

### Prerequisites

- Node.js
- n8n
- Telegram account
- Telegram Bot API token
- Groq API key
- ngrok (for local webhook access)

### 1. Start n8n

```bash
n8n start
```

### 2. Configure the webhook URL

```bash
set WEBHOOK_URL=https://YOUR-NGROK-URL/
```

Restart n8n after configuring the environment variable.

### 3. Create a Telegram Bot

- Open Telegram.
- Search for `@BotFather`.
- Send `/newbot`.
- Create your bot.
- Copy the API token.

### 4. Configure Groq

- Create an API key from [Groq Console](https://console.groq.com/).
- Add Groq credentials in n8n.
- Select an available chat model.

### 5. Build the Workflow

Connect the following nodes:

- Telegram Trigger
- AI Agent
- Groq Chat Model
- Telegram Send Message

### 6. Activate the Workflow

Publish the workflow and send a message to your Telegram bot to test automatic responses.

## 🔐 Security

- Never expose Telegram bot tokens.
- Never commit API keys to GitHub.
- Store credentials securely in n8n.
- Use environment variables for sensitive configuration.

## 📸 Project Screenshots

Add your workflow and Telegram bot screenshots here.

```markdown
![n8n Workflow](screenshots/workflow.png)

![Telegram Bot](screenshots/telegram-chat.png)
```

## 🎯 Learning Outcomes

Through this project, I explored:

- No-code and low-code automation.
- API integration.
- Webhook communication.
- AI Agent workflows.
- LLM integration.
- Real-time chatbot development.

## 🔮 Future Enhancements

- Conversation memory.
- PDF document summarization.
- Web search integration.
- Voice message processing.
- Multilingual conversations.
- Custom AI tools.
- Persistent chat history.

## 👨‍💻 Author

**S. A. Karthikeyan**

Artificial Intelligence & Data Science Student

GitHub: [Your GitHub Profile](https://github.com/)

Portfolio: [My Portfolio](https://karthikeyansaportfolio.netlify.app/)

---

⭐ If you find this project interesting, consider giving it a star!

**Built with curiosity, automation, and AI.** 🚀
