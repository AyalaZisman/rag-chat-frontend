# Agentic RAG Chat Frontend (React + Vite)

Simple chat UI for the RAG backend API.

## Setup

```bash
npm install
copy .env.example .env
```

Set `VITE_API_BASE_URL` to your Railway backend URL, for example:

```env
VITE_API_BASE_URL=https://your-api.up.railway.app
```

## Run locally

```bash
npm run dev
```

## Build

```bash
npm run build
```

## Deploy to Vercel

1. Push this repo to GitHub.
2. Import project in Vercel.
3. Framework preset: **Vite**.
4. Add env var `VITE_API_BASE_URL` with your Railway URL.
5. Deploy.
