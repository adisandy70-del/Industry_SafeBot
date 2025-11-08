# SafeBot-AI

**Universal Safety & Compliance Assistant (industry-agnostic)**

SafeBot-AI is an AI-powered assistant designed to help employees, contractors, and partners follow Health, Safety & Environmental (HSE/HSW) policies across industries. It is optimized for use with Telegram (via BotFather) and Zapier + OpenAI (no-code/low-code), but the content and prompts are reusable in other platforms.

## Features
- Context-aware answers for safety FAQs (HSW/HSE, PPE, PTW, ASR, incident reporting).
- Friendly, workplace-appropriate tone for internal chat (Telegram/Slack/Teams).
- Easy Zapier integration with OpenAI for conversational responses.
- Configurable prompts and policy templates to fit any industry.

## Repo contents
```
SafeBot-AI/
├── README.md
├── .env.example
├── prompts/
│   └── meta_prompt.txt
├── assets/
│   └── bot_logo.png
└── zapier-workflow-guide.txt
```

## Quick Start (Zapier + OpenAI + Telegram)
1. Create a Telegram bot using BotFather and get the BOT_TOKEN.
2. Create a Zap in Zapier:
   - Trigger: Webhooks by Zapier → Catch Hook
   - Action: OpenAI → Provide the `meta_prompt.txt` as system instruction or prompt
   - Action: Telegram Bot → Send Message using the bot token
3. Keep secrets out of the repo. Use environment variables or Zapier Secrets.

## .env.example
Rename `.env.example` to `.env` and populate your keys when running or deploying locally:
```
TELEGRAM_BOT_TOKEN=your_bot_token_here
OPENAI_API_KEY=your_openai_key_here
ZAPIER_WEBHOOK_URL=https://hooks.zapier.com/your/webhook/url
```

## Usage & Deployment
- Use Zapier for serverless, no-code deployments.
- For a full-code deployment, host on Replit / Render / Railway / Heroku and point Telegram webhook or poll.
- Provide your organization's FAQs in `prompts/meta_prompt.txt` to customize behavior.

## License
MIT

## Tags
#SafetyFirst #HSE #AI #Chatbot #Compliance #SafeBotAI
