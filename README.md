<p align="center">
  <img src="docs/cover.webp" width="100%" alt="AppPrivacyAPI: find out how safe an Android app is before you install it">
</p>

Give it the name of an Android app and it tells you what you'd want to know before installing: how much to trust it, what the concerns are, and whether the company behind it has leaked data before.

It puts four sources together:

- **Google Play** for ratings, downloads, developer details and reviews
- **[Have I Been Pwned](https://haveibeenpwned.com)** for known data breaches
- **A hand-written list** of well-known apps with their risks and good points
- **An AI model**, through [OpenRouter](https://openrouter.ai), for apps that aren't on the list

## Try it

```bash
curl -X POST http://localhost:8080/api/apps/batch-check \
  -H "Content-Type: application/json" \
  -d '{"packages":[{"packageId":"org.telegram.messenger","name":"Telegram"}]}'
```

```json
{
  "results": [
    {
      "packageId": "org.telegram.messenger",
      "name": "Telegram",
      "developer": "Telegram FZ-LLC",
      "playRating": 4.1,
      "downloads": "1,000,000,000+",
      "category": "Known App",
      "trustScore": 62,
      "riskLevel": "Medium",
      "breachCount": 2
    }
  ]
}
```

<sub>Shortened. Ratings and scores change over time.</sub>

## Endpoints

| Method | Path | What it does | Send |
| --- | --- | --- | --- |
| `GET` | `/api/apps/search` | Search Google Play | `?q=` and optional `&country=in` |
| `POST` | `/api/apps/analyze` | Full safety report for one app | `name`, `packageId` |
| `GET` | `/api/apps/detail` | Store details, reviews and trust score | `?packageId=` |
| `POST` | `/api/apps/batch-check` | Quick scores for many apps, without AI | `packages: [{ packageId, name }]` |
| `POST` | `/api/intel/search` | Find apps from a plain request, such as "safe UPI apps" | `query` |
| `POST` | `/api/intel/analyze` | AI privacy verdict for an app | `appName` |
| `GET` | `/api/intel/breaches` | Known breaches for a company | `?appName=` |
| `GET` | `/api/intel/feed` | Latest security news and advisories | |
| `POST` | `/api/feedback` | Leave a rating for an app | `appName`, `rating`, `deviceId` |
| `GET` | `/api/feedback/community/:appName` | Community ratings for an app | |
| `GET` | `/api/healthz` | Check that the server is up | |

## Run it

You need [Node.js](https://nodejs.org) 22.9 or newer.

```bash
git clone https://github.com/TechieGeekee/AppPrivacyAPI.git
cd AppPrivacyAPI
npm install
cp .env.example .env
npm run dev
```

Add your OpenRouter key to `.env` before the last step. The server won't start without one.

| Setting | Needed? | What it's for |
| --- | --- | --- |
| `PORT` | Yes | Port to listen on |
| `OPENROUTER_API_KEY` | Yes | AI analysis |
| `DATABASE_URL` | No | PostgreSQL, to keep cached results after a restart. Tables are created for you. |

## Built with

TypeScript, Express 5, PostgreSQL, [google-play-scraper](https://github.com/facundoolano/google-play-scraper) and the OpenRouter API.

## Good to know

- A trust score is a guide, not a security audit. AI verdicts can be wrong.
- Requests aren't limited or signed in. Add both before you put this on the public internet.

---

<p align="center">Made by <a href="https://github.com/TechieGeekee">TechieGeekee</a> · <a href="https://www.linkedin.com/in/abhinavkoolath">LinkedIn</a></p>
