# Workflows

Production n8n automation flows. Self-hosted on n8n. Import each `.json` into your n8n instance (Workflows → Import from File).

## Flows

| File | What it does |
|------|--------------|
| `LinkedIn Autopost.json` | Daily LinkedIn post engine. Cron 9AM IST → pulls HN, Dev.to, TechCrunch/Ars/Verge RSS → scores & selects a story → Mistral drafts a reflective post → emails you for approval → posts to Buffer → LinkedIn. 15 nodes. |
| `AI leadoutreach.json` | Cold-outreach backbone. Daily 9AM trigger → sends outreach → handles replies → follow-ups. 63 nodes. |
| `RAG Agent with langchain node.json` | Chat over your docs. Google Drive → Pinecone vector store → LangChain Q&A agent. |
| `Email Reply Agent.json` | Autonomous inbox responder. Watches Gmail → Groq drafts reply using a company KB → quality-gate IF → auto-sends. |
| `Daily News Summarizer.json` | Cron 9AM/6PM → GNews headlines → Gemini summary → Gmail. |
| `Daily job search.json` | Cron → Apify job scraper → dataset → Gmail alert. |
| `Task management.json` | Groq agent manages tasks in Google Sheets (create/update/delete/get). |

## Notes
- Credentials (API keys, OAuth) are not included — set them in n8n after import.
- `LinkedIn Autopost.json` is the live production flow (`Daily LinkedIn Post (Production v2)`), sanitized for export.
