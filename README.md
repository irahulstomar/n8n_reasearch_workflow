# AI Research Workflow — n8n Automation

An n8n workflow that turns Telegram messages into structured research notes in Notion, powered by Google Gemini and Serper web search.

## How It Works

```
Telegram Message → Gemini Classification → (Optional) Web Search → Notion Database
```

1. **Telegram Trigger** — Send any topic/question to your Telegram bot.
2. **Gemini Classification** — Google Gemini (`gemini-2.5-flash`) decides whether the topic needs external resources (`SEARCH`) or can be answered directly (`NO_SEARCH`).
3. **Conditional Search** — If resources are needed, the workflow queries the [Serper API](https://serper.dev/) for the top 5 results (tutorials, GitHub repos, papers, YouTube videos).
4. **Link Extraction** — A JavaScript code node formats the search results into a clean numbered list.
5. **Merge & Save** — Results are merged and saved as a new page in a Notion database with the topic title, date, and resource links.

## Workflow Diagram

```
Telegram Trigger
      │
      ▼
  Gemini (classify)
      │
      ▼
    If (SEARCH?)
   ┌──┴──┐
   ▼     ▼
Serper  Merge ◄─┐
   │         │
   ▼         │
Extract ─────┘
Links
      │
      ▼
  Merge
      │
      ▼
Notion (create page)
```

## Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- Telegram Bot (via [BotFather](https://t.me/botfather))
- Google Gemini API key
- [Serper](https://serper.dev/) API key
- Notion integration with access to a database

## Setup

1. **Import the workflow** — In n8n, go to *Workflows → Import from File* and select `AI_Research_Workflow.json`.
2. **Configure credentials** in n8n for:
   - **Telegram** — Bot token from BotFather
   - **Google Gemini (PaLM)** — Your Gemini API key
   - **Notion** — Internal integration token with access to your target database
3. **Set the Serper API key** — Open the *HTTP Request* node and add your Serper API key in the `X-API-KEY` header.
4. **Update the Notion database ID** — Open the *Create a database page* node and select your Notion database.
5. **Activate the workflow**.

## File Structure

```
├── README.md
├── AI_Research_Workflow.json
├── .gitignore
└── LICENSE
```

## License

MIT
