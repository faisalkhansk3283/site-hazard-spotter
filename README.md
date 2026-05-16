# Site Hazard Spotter

AI-powered construction site safety briefs in under 10 seconds.

## Setup

```bash
cd server
npm install
cp ../.env.example ../.env   # add ANTHROPIC_API_KEY + ANTHROPIC_BASE_URL for hackathon keys
node index.js
```

Open http://localhost:4100

Hackathon `vt-demo-hackathon-*` keys require:

```
ANTHROPIC_BASE_URL=https://api.vibetoken.lol
```

## Stack

- Vanilla HTML/CSS/JS frontend
- Express + Claude multi-agent pipeline (Vision → OSHA Verifier → Domain Validator)
