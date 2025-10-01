# Herbert Chat – Netlify + OpenAI (gpt-5-mini)

## Setup
1. Repo auf GitHub hochladen.
2. In Netlify deployen (Git → dein Repo).
3. In Netlify unter **Site settings → Environment variables** setzen:
   - `OPENAI_API_KEY` = dein API Key
4. Deploy neu starten.

## Seiten
- `index.html`: Startseite mit Button „Frag Herbert“
- `frag-herbert.html`: Chat-Seite
- Backend: `netlify/functions/herbert.js`
