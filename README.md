# YookuInc — Upwork Proposal Generator

A single-page tool that drafts tailored Upwork proposals. Paste in the job post details and your experience, and it calls Claude to write a 180–260 word proposal in a direct, no-fluff tone.

**Live demo:** none (see "Limitations").

## Inputs

- Job title, description, listed skills/stack, project type and budget/rate
- Experience level required, client hire rate, number of proposals already submitted
- Connects cost and your connects balance
- Your core skills, additional skills and relevant experience highlights

The output can be copied with one click.

## Stack

A single `proposalgenerator.html` with inline CSS and vanilla JavaScript. It calls the Anthropic Messages API (`claude-sonnet-4-20250514`) directly with `fetch`.

## Limitations

- **It needs an environment that supplies API credentials.** The request sends no API key, so it only works where calls to `api.anthropic.com` are authenticated for you (for example, as a Claude.ai artifact). Opened as a plain web page, the request fails.
- To host it publicly, put the API call behind a small server-side proxy that holds the key. Never put an API key in this file.
- The prompt is written for one freelancer (it signs off as "William / YookuInc"). Edit the prompt in the script to reuse it.

## Run locally

Open `proposalgenerator.html` in a browser (see the API limitation above).
