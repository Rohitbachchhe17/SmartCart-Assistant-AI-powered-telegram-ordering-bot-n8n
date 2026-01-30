# SmartCart-Assistant-AI-powered-telegram-ordering-bot-n8n

<!-- ========================= -->
<!-- 🌟 SmartCart README 🌟 -->
<!-- ========================= -->

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Segoe+UI&size=28&pause=1000&color=22C55E&center=true&vCenter=true&width=800&lines=SmartCart+AI+Shopping+Assistant;Voice+%2B+Text+AI+Agent+for+Telegram;Built+with+n8n+%2B+LLM+Automation;Production-Ready+AI+Workflow" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-orange?style=for-the-badge&logo=n8n" />
  <img src="https://img.shields.io/badge/Telegram-Bot-blue?style=for-the-badge&logo=telegram" />
  <img src="https://img.shields.io/badge/OpenRouter-LLM-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Voice-AI-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Google%20Sheets-Database-brightgreen?style=for-the-badge&logo=google-sheets" />
</p>

<p align="center">
  🎙️ Voice + Text AI Agent for Telegram (n8n Automation)
</p>

---

## 🛒 SmartCart – AI Shopping Assistant

> **SmartCart** is a production-ready AI shopping automation system built using **n8n**, **LLM agents (OpenRouter)** and the **Telegram Bot API**.  
It enables users to order products using **natural text or voice conversations** and stores orders automatically in Google Sheets.

🚫 This is NOT a chatbot demo  
✅ This is a real-world automation workflow

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5b0d343-d347-4c2c-9f12-8cc0778897f1" />

---

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/311b84f1-cfb2-4a7e-961b-9fe2f0f373b3" />

## 🎥 Full Demo Video

▶️ https://drive.google.com/file/d/164iU7GYocgmK4AVzLpwsrF3xTNqJTKrC/view?usp=sharing

---


## 🚀 What is SmartCart?

SmartCart allows users to:

✅ Chat or speak on Telegram  
✅ Ask for products and prices  
✅ Place orders naturally  
✅ Receive AI-powered replies  
✅ Get voice responses  
✅ Store orders automatically  

All orchestrated by **n8n automation**.

---

## ✨ Key Features

| Feature | Description |
|------|-----------|
| 🤖 LLM Intent Engine | Understands user intent using OpenRouter |
| 🎙️ Voice Input | Users can send voice messages |
| 🔊 Voice Output | Bot replies using Text-to-Speech |
| 💬 Context Memory | Multi-turn conversations supported |
| 📦 Live Product Lookup | Reads live data from Google Sheets |
| 📝 Order Storage | Automatically saves orders |
| 🔁 No Hardcoded Flow | LLM driven conversation logic |
| ⚡ Production Automation | Event-based and scalable |

---

## 💬 Live Conversation Example

User: Buy fruits
Bot: Which fruit would you like? 🍎🍌

User: Apple
Bot: How many kilograms?

User: 2
Bot: ✅ Your order has been placed successfully!


---

## 🧠 SmartCart Capabilities

### 🎙️ Voice + Text Interface
- Users can speak or type on Telegram
- Replies are generated as both text and voice

### 🤖 LLM-Based Understanding
- Uses OpenRouter LLM to extract intent, product and quantity
- No fixed commands or rules

### 💬 Conversational Memory
- n8n simple memory is used
- Maintains context across messages

### 📊 Live Product & Price Lookup
- Reads real-time product data from Google Sheets

### 📝 Automated Order Processing
- Writes structured order data to Google Sheets

---

## 🛠️ Tech Stack (Animated Style)

| Layer | Technology |
|-----|----------|
| ⚙️ Automation | n8n |
| 🤖 AI / LLM | OpenRouter |
| 🧠 Memory | n8n Simple Memory |
| 💬 Messaging | Telegram Bot API |
| 🎙️ Voice | Text-to-Speech (TTS AI) |
| 📊 Database | Google Sheets |

---

## 📊 Data Layer

### 🟢 Product Sheet

| Product | Price | Stock |
|--------|------|------|
| Apple  | 120  | Yes |
| Banana | 60   | Yes |

---

### 🟡 Order Sheet

| Name | Product | Quantity | Time |
|------|--------|---------|------|

---


## 🏗️ System Architecture

Telegram (Text / Voice)
↓
Telegram Trigger (n8n)
↓
Speech → Text (if voice)
↓
LLM Intent & Context Processing (OpenRouter)
↓
Product & Stock Lookup (Google Sheets)
↓
Order Entry (Google Sheets)
↓
Text → Voice (TTS)
↓
Telegram Reply

## 📂 Repository Structure

smartcart-ai-shopping-agent
┣ 📜 workflow.json
┣ 📸 screenshots/
┣ 📄 README.md


---

## ⚙️ Setup & Usage

### 1️⃣ Import workflow JSON

- Open n8n
- Click **Import workflow**
- Select `workflow.json`

---

### 2️⃣ Add credentials

Configure in n8n:

- ✅ Telegram Bot Token
- ✅ Google Sheets OAuth
- ✅ OpenRouter API Key
- ✅ TTS provider API key

---

### 3️⃣ Prepare Google Sheets

Create:

#### Sheet 1 – Products

Product | Price | Stock


#### Sheet 2 – Orders

Name | Product | Quantity | Time


---

### 4️⃣ Activate the workflow

Turn the workflow ON.

---

### 5️⃣ Start on Telegram

/start


---

## 🔐 Environment Variables

```env
TELEGRAM_BOT_TOKEN=your_token
OPENROUTER_API_KEY=your_key
