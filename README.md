# in10x trackers

How fast is AI moving, and what is becoming possible that wasn't before? This repo holds the data behind the trackers on [in10x.com](https://in10x.com), as plain CSV and JSON, so anyone can check it, reuse it or tell me where it is wrong.

Every number has a source link and the date it was checked. Data is only added after a check against the primary source (the method is in [in10x-evals](https://github.com/theisbuilds/in10x-evals/blob/main/tools/numbercheck-protocol.md): one agent checks, a second one tries to prove it wrong).

## What is in here

| Tracker | File | What it shows |
|---|---|---|
| Humanoids | [humanoids/deployments.csv](humanoids/deployments.csv) | 48 humanoid robots at named customers: 6 in daily work, 18 pilots, 22 planned, 2 ended. One row per robot model at one customer, with the exact words each source used ("letter of intent" is not "in production"). Sources in [humanoids/sources.csv](humanoids/sources.csv). |
| RSI (AI building AI) | [rsi/companies.csv](rsi/companies.csv) | 12 companies whose stated goal is AI that improves itself or automates research, in their own words, with funding and open research jobs. |
| RSI | [rsi/promises.csv](rsi/promises.csv) | What the labs promised about automating AI research, when, and what happened: OpenAI's research intern (done, by its own word), its automated researcher by March 2028 (open), Anthropic's "powerful AI" by early 2027 (open), and two measurements (METR inside Anthropic; the share of R&D work Claude leads). |
| RSI | [rsi/measurements.csv](rsi/measurements.csv) | Measured progress on AI doing AI research, e.g. 2-4 hour research tasks agents finished alone at OpenAI: 23% in March 2026, 46% in October (OpenAI's own estimate). |
| Space + Compute | [space-compute/launch-prices.csv](space-compute/launch-prices.csv) | What a kilo to orbit costs today ($7,000 by rideshare; over $3,300 for a whole Falcon 9 as a best case, because SpaceX's $74M price and its 22,000 kg payload are not sold together) against the ~$200/kg where Google's researchers say orbital compute could match the ground's energy costs. |
| Capabilities | [capabilities/head-to-heads.csv](capabilities/head-to-heads.csv) | Claude vs ChatGPT vs Gemini on the same question, fixed scorecard, paid plans. Full tests in [in10x-evals](https://github.com/theisbuilds/in10x-evals). |

Coming: an Unblocks tracker (bottlenecks a new paper claims to remove, with confidence levels).

## Rules
- A status word is only as strong as the source's own words. "Order", "deal" and "partnership" often mean a letter of intent.
- A maker's own claim is marked as such. Independent confirmation is named when it exists.
- Stale numbers are updated or removed, never left in place. Changes are listed in [CHANGELOG.md](CHANGELOG.md).
- No stock picks, no price targets, no investment advice.

## Found a mistake?
Open an issue with the row and a link to a better source. Corrections are welcome and credited.

Data: CC BY 4.0 (credit "in10x.com / Theis Frost"). Built by Theis Frost with AI agents.
