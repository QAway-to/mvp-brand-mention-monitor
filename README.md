# mvp-brand-mention-monitor

> Brand mention monitor — aggregates articles from NewsAPI, runs sentiment analysis, and surfaces a digest of keyword mentions.

A Next.js application that queries NewsAPI for a configurable keyword, classifies each article by sentiment (positive / negative / neutral), and presents a filterable digest. Includes a per-article detail page and a daily digest view.

## Features

- **Keyword monitoring** — configurable search term, updates on each page render
- **Sentiment classification** — positive, negative, neutral labels per article
- **Sentiment stats** — aggregate breakdown across the current result set
- **Article digest** — `/digest` page groups mentions by date and source
- **Detail view** — full article summary with source, publication date, and external link
- **Quote of the day** — motivational context panel on the main dashboard

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js (Pages Router) |
| News source | NewsAPI |
| Styling | Inline styles (dark theme) |
| Data | SSR via `getServerSideProps` |

## Getting Started

```bash
npm install
cp .env.example .env.local
npm run dev   # http://localhost:3000
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `NEWS_API_KEY` | NewsAPI key |
| `MONITOR_QUERY` | Brand keyword to track (default: `"openai"`) |

## Routes

| Path | Description |
|------|-------------|
| `/` | Main dashboard with article list |
| `/article/[id]` | Article detail |
| `/digest` | Daily digest grouped by source |

## License

MIT
