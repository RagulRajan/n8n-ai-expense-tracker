# 🤖 Universal Expense Tracker — AI-Powered Telegram Bot

An intelligent expense tracking system built with **n8n**, **OpenAI GPT**, **Telegram Bot API**, and **Google Sheets**. Track expenses, manage salaries, and get AI-powered spending insights — all through simple Telegram messages or voice notes.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT%20%2B%20Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-2CA5E0?style=flat-square&logo=telegram&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=flat-square&logo=google-sheets&logoColor=white)

---

## 🎯 Overview

Managing business expenses shouldn't require apps, logins, or spreadsheet skills. This bot lets you track every expense by simply sending a Telegram message like **"Tea 50"** or even a **voice note** saying "spent 200 on courier". The AI understands natural language, categorizes expenses automatically, logs them to Google Sheets, and sends you smart spending reports on schedule.

**Built for:** A jewellery shop's daily operations — but easily adaptable to any small business.

---

## ✨ Key Features

### 💬 Multi-Input Support
- **Text messages** — Type expenses naturally: `Tea 50`, `Courier 200, Juice 80`
- **Voice messages** — Send a voice note and OpenAI Whisper transcribes + processes it automatically
- **Corrections** — Send negative amounts to fix mistakes: `Tea -50` removes ₹50 from Tea

### 🧠 AI-Powered Intelligence (4 Modes)
| Mode | Trigger | What It Does |
|------|---------|-------------|
| **Chat** | General messages | Friendly greeting + usage instructions |
| **Expense** | Amount mentions | Parses items, categorizes, logs to Google Sheets |
| **Report** | `/today`, `/week`, `/month` | Generates spending reports with AI recommendations |
| **Salary** | `/salary`, `[name] salary` | Tracks employee advances, payments, and balances |

### 📊 Smart Reports & Analytics
- **Daily reports** — Auto-sent at 10:00 PM
- **Weekly summaries** — Auto-sent at 10:00 AM
- **Monthly reports** — Auto-sent at 8:00 PM
- **AI recommendations** — Spending pattern analysis with actionable suggestions:
  - Flags categories exceeding 30% of total spend
  - Detects rising spending trends
  - Suggests bulk-buying opportunities
  - Compares week-over-week performance

### 👥 Salary Management
- Track employee monthly salaries
- Record advance payments
- Calculate remaining balances
- View salary logs and history

### 🔒 Security
- User ID-based authorization — bot responds only to approved users
- Unauthorized access attempts are blocked with a notification

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   UNIVERSAL EXPENSE TRACKER                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  📱 INPUT LAYER                    ⏰ SCHEDULED TRIGGERS     │
│  ┌──────────────────┐              ┌──────────────────┐     │
│  │ Telegram Trigger  │              │ Daily    10:00 PM│     │
│  │ Text + Voice Msgs │              │ Weekly   10:00 AM│     │
│  └────────┬─────────┘              │ Monthly   8:00 PM│     │
│           │                        └────────┬─────────┘     │
│           ▼                                 │               │
│  ┌──────────────────┐                       │               │
│  │ 🔒 Authorization  │                       │               │
│  └────────┬─────────┘                       │               │
│           │                                 │               │
│           ▼                                 │               │
│  ┌──────────────────┐                       │               │
│  │ 🎤 Voice Process  │ (OpenAI Whisper)      │               │
│  └────────┬─────────┘                       │               │
│           │                                 │               │
│           ▼                                 ▼               │
│  ┌──────────────────────────────────────────────┐           │
│  │            🧠 AI AGENT (OpenAI GPT)           │           │
│  │  Modes: Chat | Expense | Report | Salary     │           │
│  │  Tools: Calculator | Buffer Memory            │           │
│  └──────┬──────────────┬──────────────┬─────────┘           │
│         ▼              ▼              ▼                     │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐              │
│  │📋 G.Sheets │ │💬 Telegram │ │📧 Gmail    │              │
│  │ Log Data   │ │ Reply User │ │ Reports    │              │
│  └────────────┘ └────────────┘ └────────────┘              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Workflow Engine** | n8n | Orchestrates the entire automation (33 nodes) |
| **AI Model** | OpenAI GPT | Natural language understanding & report generation |
| **Speech-to-Text** | OpenAI Whisper | Voice message transcription |
| **Bot Interface** | Telegram Bot API | User input/output via mobile |
| **Database** | Google Sheets | Expense logs, salary records, employee data |
| **Email** | Gmail API | Automated report delivery |
| **Logic** | JavaScript (n8n Code nodes) | Data processing, formatting, response parsing |

---

## 📦 Workflow Nodes (33 Total)

| Category | Nodes | Description |
|----------|-------|-------------|
| **Triggers** | 4 | Telegram webhook + 3 scheduled triggers (daily/weekly/monthly) |
| **Authorization** | 3 | User verification + unauthorized response |
| **Voice Processing** | 3 | Get file URL → Download → Transcribe (Whisper) |
| **Data Processing** | 5 | Merge, format, prepare data for AI, clean for Sheets/Salary |
| **AI Engine** | 4 | AI Agent + OpenAI Chat Model + Memory + Calculator |
| **Response Handling** | 3 | Process AI output, conditional logging check |
| **Output** | 6 | Telegram replies + Google Sheets logging + Gmail reports |
| **Reporting** | 5 | Report generation, employee/salary data reads |

---

## 🚀 Setup & Installation

### Prerequisites
- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- [Telegram Bot](https://core.telegram.org/bots#creating-a-new-bot) — create via @BotFather
- [OpenAI API Key](https://platform.openai.com/api-keys)
- [Google Sheets API](https://developers.google.com/sheets/api) — OAuth2 credentials
- [Gmail API](https://developers.google.com/gmail/api) — OAuth2 credentials (for email reports)

### Step 1: Import the Workflow
1. Download `Universal_Expense_Tracker.json` from this repo
2. Open your n8n instance
3. Go to **Workflows** → **Import from File**
4. Select the JSON file

### Step 2: Configure Credentials
Replace these placeholders in the workflow:

| Placeholder | Where to Get It |
|------------|----------------|
| `YOUR_TELEGRAM_BOT_TOKEN` | @BotFather on Telegram |
| `YOUR_USER_ID` | Send `/myid` to @userinfobot on Telegram |
| `YOUR_CHAT_ID` | Same as User ID for private chats |
| `YOUR_GOOGLE_SHEET_ID` | From your Google Sheets URL |
| `CREDENTIAL_ID` | Auto-generated when you connect accounts in n8n |

### Step 3: Set Up Google Sheets
Create a Google Sheet with these columns in **Sheet1**:

```
Date | Tea | Repair | Customer Courier | IJ Expenses | Beta | Juice | 
Water Cane | Sri Ram Courier | Generator Diesel | Pooja Oil | Tea Cup | 
A4 papper | Bovonto | Shiprocket Recharge | EB bill | Influencers Payment | 
Employee Salary | Social Media Ads Payment | Others | Travel Expense
```

### Step 4: Activate
1. Connect all credentials in n8n (Telegram, OpenAI, Google Sheets, Gmail)
2. Update the authorized User ID in the "Check Authorization" node
3. Click **Activate** on the workflow
4. Send a message to your bot on Telegram!

---

## 💡 Usage Examples

### Adding Expenses
```
You: Tea 50
Bot: ✅ Expense Updated! 📅 15-Mar-2026 📂 Tea 💰 ₹50

You: Courier 200, Juice 80
Bot: ✅ Expense Updated! 📅 15-Mar-2026 📂 Courier, Juice 💰 ₹200, ₹80

You: 🎤 (voice) "spent three hundred on generator diesel"
Bot: ✅ Expense Updated! 📅 15-Mar-2026 📂 Generator Diesel 💰 ₹300
```

### Correcting Mistakes
```
You: Tea -50
Bot: ✅ Corrected! Removed ₹50 from Tea (minimum ₹0)
```

### Getting Reports
```
You: /today
Bot: 📊 Daily Expense Report — 15 Mar 2026
     Tea: ₹150 | Courier: ₹400 | Diesel: ₹300
     Total: ₹850
     💡 Smart Suggestions:
     1. Courier costs are 47% of today's spend — consider bulk shipping
     2. Tea expenses are consistent — negotiate a monthly deal
```

### Salary Management
```
You: /salary
Bot: 👥 Employee Salary Status
     Ravi: ₹15,000/month | Advance: ₹5,000 | Balance: ₹10,000
     Kumar: ₹12,000/month | Advance: ₹0 | Balance: ₹12,000
```

---

## 🔧 Customization

### Add New Expense Categories
Edit the AI Agent's system prompt in the `AI Agent1` node. Add your new category to the `KNOWN COLUMNS` list and create the corresponding column in Google Sheets.

### Change Report Schedule
Modify the schedule trigger nodes:
- `Daily Schedule 10 PM` — Adjust time/frequency
- `Weekly Schedule 10 AM` — Change day of week
- `Monthly Schedule 8 PM` — Change date of month

### Multi-User Support
Add additional authorized User IDs in the `Check Authorization` node to allow multiple team members.

---

## 📁 Project Structure

```
├── Universal_Expense_Tracker.json   # n8n workflow (import this)
├── README.md                         # This file
├── screenshots/                      # Workflow screenshots (optional)
│   ├── workflow-overview.png
│   ├── telegram-demo.png
│   └── report-example.png
└── docs/                             # Additional documentation (optional)
    └── google-sheets-setup.md
```

---

## 🤝 Contributing

Contributions are welcome! Here are some ideas for improvements:
- [ ] Add support for multiple currencies
- [ ] Integrate with accounting software (Zoho, QuickBooks)
- [ ] Add photo/receipt scanning via OCR
- [ ] Build a web dashboard for expense visualization
- [ ] Add budget alerts when spending exceeds thresholds

---

## 👤 Author

**Ragul Varatharajan** — AI Automation Specialist

- 🔗 LinkedIn: [linkedin.com/in/ragulvaratharajan](https://www.linkedin.com/in/ragulvaratharajan/)
- 💻 GitHub: [github.com/RagulRajan](https://github.com/RagulRajan)
- 🛠️ Skills: n8n • LangChain • Python • Claude API • OpenAI API • AI Agents • Prompt Engineering

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  <b>Built with 🤖 AI + ⚡ n8n Automation</b><br>
  <i>If you found this useful, give it a ⭐!</i>
</p>
