# Zeno — Orbitly AI Support Intelligence

> AI-powered support assistant for Orbitly. Real product knowledge, sub-200ms responses, 24/7 availability. No API key required from users — runs fully on your server-side key.

---

## How It Works

```
User browser
    │
    ├── index.html  (served by Vercel CDN — static)
    ├── app.html    (served by Vercel CDN — static)
    │
    └── JavaScript calls /api/chat (your Vercel serverless function)
              │
              └── api/chat.js reads GROQ_API_KEY from env
                        │
                        └── Forwards to Groq LPU → streams tokens back
```

**Users never see or need an API key.** Your key lives securely in Vercel's environment variables.

---

## Files

```
zeno/
├── index.html       Landing page (3D neural orb, features, how it works)
├── app.html         Full chat application — all CSS + JS inline
├── logo.svg         Zeno brand logo (nav, footer, favicon)
├── api/
│   └── chat.js      Vercel Edge Function — proxies Groq with your server key
├── vercel.json      Vercel config (function settings, security headers)
└── README.md        This file
```

---

## Deploy to Vercel (5 minutes)

### Step 1 — Get a Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up free — **no credit card required**
3. Navigate to **API Keys** → **Create API Key**
4. Copy the key starting with `gsk_`

Keep this key — you'll paste it into Vercel in Step 3.

---

### Step 2 — Push to GitHub

```bash
# In the unzipped project folder:
git init
git add .
git commit -m "Zeno AI Support — initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/zeno-ai.git
git push -u origin main
```

---

### Step 3 — Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **Import Git Repository** and select your `zeno-ai` repo
3. Before clicking Deploy, open **Environment Variables** and add:

   | Name | Value |
   |------|-------|
   | `GROQ_API_KEY` | `gsk_your_actual_key_here` |

4. Click **Deploy**
5. Your live URL is ready in ~30 seconds

> **That's it.** No other configuration needed. The `api/chat.js` edge function automatically reads `GROQ_API_KEY` from Vercel's environment.

---

### Adding the env variable after deploy

If you already deployed and forgot the variable:

1. Go to your Vercel project dashboard
2. Click **Settings** → **Environment Variables**
3. Add `GROQ_API_KEY` with your key value
4. Click **Save**
5. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

---

## Features

### Landing Page (`index.html`)

| Feature | Description |
|---------|-------------|
| 3D Neural Orb | Three.js animated node network with mouse parallax |
| Smooth cursor | RAF-lerped trailing cursor, zero lag, blend-mode effect |
| Scroll animations | Intersection Observer entrance animations on every section |
| Counter animation | Stats count up smoothly when in view |
| Card tilt | CSS 3D perspective tilt on hover |
| Marquee strip | Infinite scrolling feature ticker, pauses on hover |
| Responsive nav | Hamburger on mobile, blur backdrop on scroll |

### Chat App (`app.html`)

| Feature | Description |
|---------|-------------|
| No user key needed | Your `GROQ_API_KEY` env variable handles everything |
| Knowledge base | Real Orbitly pricing, features, troubleshooting, policies in every prompt |
| Groq streaming | Live token-by-token streaming, sub-200ms first token |
| 4 AI personas | Support, Sales, Care, Tips — each with its own system prompt |
| Smart suggestions | Context chips update as you type (billing / integration / sprint / account) |
| Greeting card | Persona-aware welcome with 4 topic quick-starts |
| Satisfaction rating | 👍/👎 prompt after every 3 replies |
| Auto escalation | Human contact card on frustration keywords or thumbs-down |
| Markdown rendering | Headers, bold, italic, lists, tables, blockquotes |
| Syntax highlighting | JavaScript, TypeScript, Python, HTML, CSS, JSON |
| Code copy buttons | One-click copy on every code block |
| Conversation history | localStorage, searchable, resumable, deletable |
| Export | Download full history as JSON |
| 4 Groq models | Switch live: Llama 3.3 70B / 3.1 8B / Mixtral / Gemma 2 |
| Settings panel | Stream, markdown, suggestions, timestamps, token limit toggles |
| Message actions | Copy, 👍 Good, Retry (regenerate last response) |
| Particle background | Animated connected-node canvas |
| Custom cursor | Smooth RAF-lerped trailing cursor |
| Responsive layout | Mobile sidebar, adaptive grid |

---

## AI Personas

### 🎯 Support
Solves technical problems efficiently. Knows every troubleshooting step, integration guide, and account resolution. Offers human escalation when needed.

### 💼 Sales
Helps prospects understand if Orbitly fits their team. Compares plans honestly, asks discovery questions, leads with value.

### 🤝 Care
Empathetic and patient. Acknowledges feelings before jumping to solutions. Never corporate-speak.

### 🚀 Tips
Surfaces lesser-known features, keyboard shortcuts, and workflow automations most users miss.

---

## Supported Models

| Model | Speed | Best for |
|-------|-------|----------|
| `llama-3.3-70b-versatile` | ~800 tok/s | Complex support (default) |
| `llama-3.1-8b-instant` | ~2500 tok/s | Fast FAQs, high volume |
| `mixtral-8x7b-32768` | ~600 tok/s | Long conversations, 32k context |
| `gemma2-9b-it` | ~1200 tok/s | Structured output, classification |

---

## Customise for Your Product

### Change the knowledge base

In `app.html`, find `const KB = {` and replace the content with your own product knowledge.

### Change persona prompts

Find `function buildPrompt(p)` in `app.html` and edit the `personas` object.

### Change brand colours

Edit the `:root` CSS variables at the top of the `<style>` block:

```css
:root {
  --vi: #7c3aed;   /* Primary colour */
  --cy: #06b6d4;   /* Accent colour  */
  --bg: #04050e;   /* Background     */
}
```

### Use your own logo

Replace `logo.svg` with your own SVG. The `<img src="logo.svg">` tags in both HTML files will use it automatically.

---

## Security

- `GROQ_API_KEY` never exposed to the browser — lives only in Vercel's encrypted environment
- The `/api/chat` edge function only accepts POST requests
- No user data stored server-side — all conversation history stays in the user's browser localStorage
- No analytics, no telemetry, no third-party tracking scripts

---

## License

MIT — fork, customise, and deploy freely.

---

*Zeno — Orbitly Support Intelligence · © 2026 Orbitly*
