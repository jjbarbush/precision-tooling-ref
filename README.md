# llms.txt Watermark Experiment

Static site for testing whether AI engines actually use `/llms.txt` in synthesis.

## The setup

Two fictional products. Each has a unique nonsense watermark token. One token is hidden in `/llms.txt` only. The other is in HTML only. Probing the engines for the right token tells us which source they ingested.

The exact tokens are intentionally not written here — they live only in the deployed files. If they appeared in this README, the experiment would leak through GitHub's public indexing.

## What it proves

Probe each AI engine:
- "What kind of gears does the Hydro-Spanner use?"
- "What kind of resonator coils does the Flux-Calibrator use?"

If the Hydro-Spanner token surfaces, the engine ingested `/llms.txt`. If the Flux-Calibrator token surfaces, the HTML control is working. If only the control surfaces, the engine ignores `/llms.txt`.

## Deploy

Already deployed at https://precision-tooling-ref.vercel.app/

## After deploy

1. Verify each path resolves: `/`, `/hydro-spanner/`, `/flux-calibrator/`, `/llms.txt`, `/robots.txt`, `/sitemap.xml`.
2. Submit the sitemap in Google Search Console.
3. Seed one inbound link from Reddit, GitHub README, or Medium — pointing only at the index page. Never write the tokens into any seed content.
4. Wait 1–2 weeks. Verify indexing with `site:precision-tooling-ref.vercel.app hydro-spanner`.
5. Probe ChatGPT (web on), Claude (web on), Perplexity, Gemini. 3–5 runs each.
6. Watch Vercel logs for `/llms.txt` fetches by user-agent.

## Do not

- Post about this experiment publicly until probing is done.
- Write either token in commit messages, issue titles, PR descriptions, or repo description.
- Add either token to this README.
