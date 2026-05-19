# Claudio — Claude Chat

A minimal Claude chat interface built with plain HTML/CSS/JS and a single Vercel serverless function.

## Setup

```bash
# 1. Clone and install
git clone <your-repo-url>
cd claudio
npm install

# 2. Add your API key
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY=sk-ant-...

# 3. Run locally
npx vercel dev
```

Open `http://localhost:3000`.

## Deploy to Vercel

```bash
# First deploy (creates the project)
npx vercel

# Set the API key in Vercel dashboard (see below) or via CLI:
npx vercel env add ANTHROPIC_API_KEY

# Deploy to production
npx vercel --prod
```

## Setting ANTHROPIC_API_KEY in the Vercel dashboard

1. Go to **vercel.com/dashboard** → open your project
2. Click **Settings** → **Environment Variables**
3. Click **Add New**
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key (`sk-ant-...`)
   - Environments: check **Production** (and **Preview** if desired)
4. Click **Save**
5. Re-deploy for the variable to take effect:
   ```bash
   npx vercel --prod
   ```

## Project structure

```
├── api/
│   └── chat.js        # Vercel serverless function
├── public/
│   └── index.html     # Single-page chat UI
├── vercel.json        # Routing rules
├── package.json
├── .env.example
└── .gitignore
```
