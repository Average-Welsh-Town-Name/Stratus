# Stratus

Connect two ideas, one AI-judged link at a time. Three connections a day, one minute each. Each accepted link costs 100 points; rejected tries are free; lower is better.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The whole game: sky, clouds, timer, scoring. |
| `api/judge.js` | The judge. A small server function that asks an AI model to rule on one link. |
| `package.json` | Tells the host which Node version to use. No dependencies. |
| `stratus.html` | The older copy that only works inside Claude. Not deployed. Safe to delete. |

## Put it online (Vercel)

1. **Get an API key.** Create an account at console.anthropic.com, add a small prepaid balance, and create an API key. Set a monthly spend limit while you are there.
2. **Make a GitHub repo** from this folder and push it.
3. **Import the repo into Vercel** (Add New > Project). Framework preset: Other. No build command.
4. **Add the key in Vercel** under Settings > Environment Variables:
   - `ANTHROPIC_API_KEY` = your key
   - `JUDGE_MODEL` = optional, defaults to `claude-haiku-5-5`
5. **Deploy.** Redeploy after adding or changing a variable.
6. **Optional:** add a domain under Settings > Domains.

Never put the API key in `index.html` or commit it to the repo.

## How cost is kept down

- **CDN cache:** every ruling is cached for 30 days by its exact link, so the same link is paid for once.
- **Rate limit:** one visitor can ask for 60 uncached rulings per 10 minutes. It is per server instance, so treat it as a speed bump, not a wall.
- **Short answers:** each ruling is capped at 200 output tokens.
- **Spend limit:** the cap you set in step 1 is the real backstop.

## Things to know

- Scores are saved in each player's browser only. There are no accounts and no leaderboard.
- The daily pairs are the 45 in `POOL` near the top of the script in `index.html`. They repeat every 15 days. Add more there.
- Add `?dev` to the address to get a "Play again" button for testing.
- To change the judge's rules, edit `RULES` in `api/judge.js`, then raise `RULES_VERSION` in `index.html` by one so old cached rulings are not reused.
