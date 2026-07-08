# AI Summary Agent

A Chrome extension with a floating cartoon agent 👾 that summarizes any webpage's text (or its main image) using AI, with text-to-speech playback in English and Hindi.

## Project Structure

```
.
├── extension/          # Chrome extension (frontend)
│   ├── manifest.json   # Extension config (Manifest V3)
│   ├── content.js      # Injected script: draggable agent + summary bubble
│   ├── style.css        # Styling for agent + bubble
│   └── icon.png         # Extension icon
│
└── backend/             # Serverless API (Vercel)
    ├── package.json
    └── api/
        └── summarize.js # POST endpoint that calls Groq's LLM API
```

## How It Works

1. The extension injects a small floating agent icon onto every page.
2. Clicking it grabs either your selected text or the page's visible text (or its biggest image if there's not enough text).
3. That content is sent to the backend, which calls the Groq API (`llama-3.1-8b-instant`) to generate a 3-line summary.
4. The summary is shown in a popup bubble, with buttons to read it aloud in English or Hindi.

## Setup

### 1. Backend (Vercel)

```bash
cd backend
npm install
```

Deploy to [Vercel](https://vercel.com), and set an environment variable:

```
GROQ_API_KEY=your_groq_api_key_here
```

Get a free API key from [console.groq.com](https://console.groq.com).

After deploying, note your deployment URL (e.g. `https://your-project.vercel.app`).

### 2. Extension

1. Open `extension/content.js` and update the fetch URL(s) to point to your own deployed backend instead of the existing placeholder URLs.
2. Go to `chrome://extensions` in Chrome.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the `extension/` folder.
5. Visit any webpage and click the floating agent icon.

## Notes

- The backend keeps your Groq API key server-side via environment variables — never hardcode it in the extension.
- Image summarization currently points to a second endpoint; you'll need to add that route to the backend if you want image support to work end-to-end.

## License

MIT
