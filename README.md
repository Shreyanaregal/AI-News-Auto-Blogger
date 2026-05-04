# 📰 AI News Auto-Blogger & Email Automation

An automated AI content engine built with n8n that fetches 
the latest AI news daily, generates a professional blog post 
using Groq LLM, and sends it automatically via Gmail.

## 🔧 Tech Stack
- **Automation**: n8n (self-hosted)
- **News Fetching**: SerpAPI
- **LLM**: Groq (Llama-3.3-70b-versatile)
- **Email**: Gmail
- **Framework**: LangChain (Basic LLM Chain)

## ✨ Features
- ⏰ Daily automated trigger (runs at 8 AM)
- 📡 Fetches top 10 latest AI news articles
- 🤖 Auto-generates full blog post with title & sections
- 📧 Sends formatted blog post via Gmail automatically

## 🚀 How It Works
1. Schedule Trigger fires daily at 8 AM
2. SerpAPI fetches latest AI news
3. Code node extracts and formats news text
4. Groq LLM generates a full blog post
5. Gmail sends the blog post via email

## ⚙️ Setup
1. Import `workflow.json` into n8n
2. Add SerpAPI key in HTTP Request node
3. Add Groq API key in Groq credentials
4. Connect Gmail account via OAuth2
5. Activate the workflow
