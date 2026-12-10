# FindComplain

A market-research tool that scans Reddit for people complaining about problems, runs each complaint through an LLM, and surfaces viable app ideas worth building.

## Why this idea

As a solo developer looking for my next project, the hardest part isn't building — it's finding a problem worth building for. Reddit already has entire communities built around this exact need ("SomebodyMakeThis", "AppIdeas", "Lightbulb", "mildlyinfuriating"), full of people describing gaps and frustrations in public, for free. Rather than browsing those manually, I built a pipeline that does it automatically: crawl target subreddits, ask an LLM to judge whether each complaint describes a real, buildable app idea, score its viability, and keep a running dashboard of the best candidates. It's a deliberately self-referential project — an app-idea generator that was itself born from browsing app-idea subreddits.

## How it works

A Spring Boot backend with a React + TypeScript frontend, backed by PostgreSQL.

- **Reddit crawling** — `RedditCrawlerService` fetches posts from configured subreddits via the Reddit API (`RedditApiConfig`), with a mock mode so the whole pipeline can be tested without real API credentials.
- **LLM analysis** — `AppIdeaService` sends each post through `langchain4j`'s `OpenAiChatModel` (configurable model/API key via `LlmConfig`, also with a mock mode) and parses back a structured `AppIdeaAnalysisResult`: whether the complaint represents a viable app idea, a viability score, a proposed app name, and a problem summary. Ideas scoring below a threshold (5) are discarded; posts already analyzed are skipped by Reddit post ID to avoid duplicate work.
- **Scheduled discovery** — `IdeaDiscoveryScheduler` runs automatically once a day (`@Scheduled(cron = "0 0 9 * * *")`) across a fixed list of default subreddits plus any custom subreddits a user adds through the API, with a short sleep between subreddits to stay under Reddit's rate limits. It can also be triggered manually.
- **Persistence** — results are stored as `AppIdea` entities in PostgreSQL (via `AppIdeaRepository`), including the original Reddit post, the LLM's structured output, and a bookmark flag so promising ideas can be starred for later.
- **API** — a Spring REST controller (`AppIdeaController`) exposes endpoints to list/bookmark ideas, trigger discovery for a specific subreddit or on demand, and manage the custom subreddit list, documented via Swagger UI.
- **Frontend** — a Vite + React + TypeScript app (Tailwind for styling) that lists discovered app ideas with pagination, pulling from the backend API (`services/api.ts`).

## Setup

```bash
docker-compose up -d        # PostgreSQL

cd backend
./gradlew bootRun           # http://localhost:8080, Swagger UI at /swagger-ui.html

cd frontend
npm install
npm run dev                 # http://localhost:5173
```

Mock mode is on by default so the full workflow runs without any external credentials. For real data, set Reddit API credentials (`REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, `REDDIT_MOCK_MODE=false`) and an LLM key (`LLM_API_KEY`, `LLM_MODEL`, `LLM_MOCK_MODE=false`) — see `.env.example`.
