# News Feed App

React + Vite + Tailwind app to browse live news with search, categories, pagination, and dark mode.

## Setup

1. Install deps:

```bash
npm install
```

2. Create `.env` from example and add your API key(s):

```bash
cp .env.example .env
```

Populate one of:
- `VITE_GNEWS_KEY` (default API used)
- `VITE_NEWSAPI_KEY` (if you switch API_SOURCE in `src/App.tsx`)

3. Start dev server:

```bash
npm run dev
```

## Notes
- Uses functional components with hooks.
- Tailwind for styling; dark mode toggle persists to localStorage.
- Optional: switch API between GNews and NewsAPI inside `src/App.tsx`.


