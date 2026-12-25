AI Agency Operations & Client Triage Automation

An end-to-end AI operations system built with Make.com, Monday.com, Slack, Gmail, and LLMs (OpenAI / Google Gemini) to eliminate manual inbox triage, prevent duplicate project tasks, and automate daily executive reporting.

Business Problem

Digital agencies lose hours every week manually reading client emails, creating duplicate tasks across project boards, drafting routine status replies, and compiling daily workload summaries.

Architecture & Workflows


1. Intelligent Email Triage & Deduplicated Task Sync

• Trigger: Watches incoming client emails in Gmail.
• AI Classification & Sentiment: Uses structured JSON prompting to filter out spam/noise, assign priority (High, Medium, Low), categorize requests, and detect At-Risk client sentiment.
• Zero-Duplicate Monday.com Sync: Queries existing board items by Gmail Thread ID. Creates a new task only if none exists; otherwise appends follow-ups as updates on the existing item.
• Human-in-the-Loop Replies: Generates a contextual reply saved strictly as a Gmail Draft for human review before sending.
• Instant Team Alerts: Posts a formatted summary to Slack (#client-alerts).

2. Automated Daily Executive Briefing

• Trigger: Scheduled daily run pulling active items from Monday.com.
• Aggregation & Synthesis: Combines task statuses and priorities and generates an executive-ready Slack digest highlighting urgent items, category workload, and potential bottlenecks without manual time-tracking.

Tech Stack

• Automation: Make.com (Routers, Filters, Text Aggregators, JSON Parsing)
• AI / LLM: Google Gemini API / OpenAI API (Structured JSON Output)
• Project Management: Monday.com
• Communication: Gmail & Slack Bot API

Repository Contents

• /blueprints/ – Importable Make.com .json scenario files
• /screenshots/ – Workflow canvases, Monday.com board, and Slack outputs
