# What Congress Does

**Live site: [what-congress-does.vercel.app](https://what-congress-does.vercel.app/)**

Elected officials file thousands of bills, and few become law. This site follows the 119th Congress: which laws have been enacted, which bills are moving, and who is writing them. It covers more than 20,000 bills and resolutions, and every member who has served this Congress, and it updates nightly.

## What you can do

- **Browse enacted laws** by policy area, bipartisan support, and time to enactment
- **See what's moving**: bills that recently cleared committee, passed a chamber, or were signed
- **Compare members** on bills sponsored, how far those bills got, and how often they write with the other party
- **Look up a legislator** to see their bills and who they work with across the aisle

## How it works

A GitHub Action runs every night and:

1. Pulls new and changed bills from the Congress.gov API
2. Uses Claude to write a short, neutral summary of bills that don't have an official one yet
3. Rebuilds the site's data and commits it, which keeps the live site current

The pipeline is Python. The site is plain HTML, CSS, and JavaScript reading static JSON, with no framework, database, or server to maintain.

## About the AI summaries

The Congressional Research Service writes the official bill summaries, but they can take months, and many bills never get one. Claude fills the gap from the bill text alone, under instructions to describe what a bill would do and nothing about its merits. Each one is labeled as AI-written, and the official summary replaces it once published.

So far that's about 14,600 summaries for roughly $15 in API costs, using Claude Haiku and batch processing. A spending cap is built in.

## Judgment calls

- **"Bipartisan" is a strict test.** A bill counts only if a member of the other party's caucus signed on at introduction, not later.
- **Symbolic resolutions aren't ranked**, so commemorative measures don't inflate anyone's total.
- **The House and Senate are ranked separately**, because the jobs aren't comparable.
- **Bills folded into larger packages are undercounted.** If a bill's text becomes law inside a spending bill, the original gets no credit here.

The [methodology page](https://what-congress-does.vercel.app/methodology.html) has the full definitions and known limits.

## Running it yourself

To preview the site locally, clone the repo and run `python -m http.server` in its root folder, then open `http://localhost:8000`.

To run the pipeline in your own fork, add two repository secrets: `CONGRESS_API_KEY` ([free from Congress.gov](https://api.congress.gov/sign-up/)) and `ANTHROPIC_API_KEY`. Then start "Update Congress data" from the Actions tab. The first full load takes several nightly runs because of API rate limits.

Settings, including which Congress to track, are in `pipeline/config.py`. Summary settings, including the spending cap, are at the top of `pipeline/summarize.py`.

## Sources

Bill data is from the Congress.gov API and govinfo. Member data and photos are from [unitedstates/congress-legislators](https://github.com/unitedstates/congress-legislators).

Built by [Jay Nargundkar](https://github.com/jaynarg).
