# MailPit — AI Gmail Categorizer

A premium AI-powered Gmail automation that reads, categorizes, labels, and stars your emails automatically.

## Features

- 🤖 **AI Categorization** — Claude reads your inbox and classifies emails into 5 categories:
  - AI & Tech News
  - Receipts & Billing
  - Education & Events
  - Security & Account Alerts
  - Urgent / Action Required
- 🏷️ **Auto-labeling** — Creates and applies `MailPit/*` labels in Gmail
- ⭐ **Auto-starring** — Stars urgent and security emails directly in Gmail
- ↻ **Auto-polling** — Checks for new emails every 15 minutes with a live countdown timer
- 🔔 **Notifications** — Toast alerts for urgent emails as they arrive

## Tech Stack

- Vanilla HTML/CSS/JS (single file)
- [Anthropic Claude API](https://anthropic.com) — `claude-sonnet-4-20250514`
- Gmail via [Anthropic MCP](https://docs.claude.ai)

## Design

Premium black & white editorial aesthetic using:
- **Playfair Display** — display headings
- **Cormorant Garamond** — body text
- **DM Mono** — data and UI chrome

## Usage

Open `index.html` in a browser (or visit the Vercel deployment), then click **Categorize Inbox**. The app will:
1. Connect to your Gmail via MCP
2. Classify emails with Claude AI
3. Apply Gmail labels
4. Star urgent emails
5. Auto-poll every 15 minutes

## Deployment

Deployed on Vercel as a static site.
