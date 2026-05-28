# Praxis LinkedIn Outreach Tool

A personal LinkedIn outreach tracker for the Praxis community — 522 mentors and summit attendees, with AI-generated connection notes.

## Features
- Browse all 522 Praxis contacts
- Search and filter by source, status
- AI-generated personalized LinkedIn connection notes (via Anthropic API)
- One-click LinkedIn search for each person
- Track who you've connected with (saved in browser localStorage)
- Progress bar

## Setup

### 1. Clone and install
```bash
git clone <your-repo-url>
cd praxis-linkedin
npm install
npm run dev
```

### 2. Get an Anthropic API key
Go to [console.anthropic.com](https://console.anthropic.com) → API Keys → Create key.

### 3. Add your key in the app
Click **⚙️ Settings** in the top right and paste your API key. It's stored only in your browser's localStorage — never sent anywhere except directly to Anthropic.

## Deploy to Vercel (free)
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. Click Deploy — done. You'll get a shareable URL instantly.

## Notes
- Each user's "Mark Done" progress is stored in their own browser — independent per person, which is ideal for a cohort
- LinkedIn has daily connection limits (~20–30/day recommended to avoid flags)
- The AI Draft Note feature requires each user to enter their own Anthropic API key
