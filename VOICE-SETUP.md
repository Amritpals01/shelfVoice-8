# ShelfSafe Voice Setup

## What changed
- Deepgram remains fully decoupled from page code.
- Chain mode now runs as a long-lived voice session instead of restarting the microphone after each utterance.
- Token requests are stretched to a 30-minute TTL by default to reduce reconnect churn.
- A command queue was added so chained commands execute in order.
- Runtime state for current page and modal context was moved into a dedicated voice store.
- Vercel backend entry (`backend/serverLive.js`) now includes `/api/voice/*` routes.

## Where to paste keys
Update these files before running or deploying:
- `backend/.env`
- `backend/.env.example`

Set:
- `DEEPGRAM_API_KEY=`
- `GROQ_API_KEY=`

## Local run
### backend
```bash
cd backend
npm install
npm run dev
```

### frontend
```bash
cd frontend
npm install
npm run dev
```

## Vercel
Set the same backend env vars in the Vercel project settings.
Frontend only needs the normal `VITE_*` values and does not expose the Deepgram or Groq secret keys.


## API base behavior
- Local dev defaults to `http://localhost:5003/api` when the frontend is running on localhost.
- Production/Vercel defaults to same-origin `/api` when `VITE_API_BASE_URL` is not set.
- If frontend and backend are deployed as separate Vercel projects, set `VITE_API_BASE_URL=https://your-backend-domain.vercel.app/api`.
