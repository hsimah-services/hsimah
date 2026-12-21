---
title: [artechive] A Self-Hosted Archive for Agent Artefacts
date: 2026-12-21
description: Any agent in the house can keep a small page it made - checked by scripts, lint and a local model, committed to git and served by nginx
---

> NB: All URIs rendered in this post are local access only. No one outside my condo can access the `loft` subdomain (I hope).

## What's an artefact?
Our agents produce a lot of content for us - chats, code, images etc. Often we need to keep track of this in a semi-permanent, shareable and updateable format. I am not sure who coined the term artefact (or artifact) first, but it's now the term used across many LLM products.

Some examples could be a code fiddle, a planning doc or a report summary of your team's recent deliverables. You want something with a URI, which looks good and is wholly owned and updated by the LLM.

I did some consulting on the internal artefact tool at work - handling custom types (markdown, HTML, video, spreadsheets etc) at scale (I think we are seeing millions created every week). I decided to take that knowledge and build a self-hosted artefact creation and host solution.

## Introducing the artefact archive: `artechive`
![The artechive logo: a pixel-art artichoke](/assets/artechive-logo.svg)
*Artefact archive, artechive, artichoke.*

This weekend Claude and I put our heads together to crank out the base functionality. The idea was any agent or model could build an artefact page. We would have a library of committed artefacts to be referred to in future. Artefacts would run through some basic deterministic safety rules followed by an agentic review. Artefacts are then committed to a local git repo and served by nginx on our local network. An MCP server provides the agentic interactivity.

`artechive` artefacts can be interactive, using HTML, CSS and JavaScript. Every top level artefact directory defines an artefact, using some sane conventions - one directory, one slug, one entry file (`index.html`, `index.md` or `workflow.json`), and the `artefact.json` describing it.

There is no backend service to call, and artefacts can't load or call anything off the server. The Content-Security-Policy enforces it, so a CDN link won't load at all.

At this time slugs are permanent URLs. A deleted slug is retired for good and answers `410`. Every artefact shares one `origin`, so `localStorage.clear()` would wipe everyone's data.

We have local lint rules providing feedback for the reviewing agent for these caveats.

How an artefact is created:

```text
agent ──MCP──▶ artechive-intake ──validate, lint, review──▶ commit to voyagr main
                                                                   │
browser ◀── nginx (artechive) ◀── artechive-sync (pulls every 5 min, validates, swaps in)
```

## Making an Artefact
This morning my testing artefact was to build a simple tip calculator. I used our Open WebUI instance, `sputnik` with a brief prompt. The current model is `gpt-oss` but this is configurable to use any available model.
  - Sent "make a small tip calculator for artechive and preview it".
  - Watched the agent execute `get_rules` → builds the page → `preview_artefact` → a private preview URL.
  - After playing with the preview I sent "looks good commit it" → `submit_artefact` → `get_submission` twice → committed and live at `/a/tip-calculator/`.

![Open WebUI on the left, where the model calls artechive's tools to build, preview and commit a tip calculator. On the right, the committed tip calculator is open in the browser at artefacts.loft.hsimah.com](/assets/artechive-tip-calculator.jpg)
*Two prompts, from "make a small tip calculator" to a live page.*

`artechive` provides an intake skill (`artefact-intake`) which tells an agent how to use the tool. The MCP server is the entry point, and `scripts/artechive` (`curl` and `jq`) covers agents without MCP functionality (e.g. `pi`). The `/agents/` page and `/llms.txt` have the setup for each harness.

## MCP and Intake
The MCP server is fairly straightforward. We have seven tools: `get_rules`, `preview_artefact`, `submit_artefact`, `get_submission`, `list_artefacts`, `get_artefact` and `delete_artefact`.

Agents are encouraged to generate an initial preview. A preview runs the rule checks and lint, then serves the page at an unguessable URL for an hour. Nothing is committed but the artefact can be reviewed interactively in the browser.

Once we're happy with the artefact, the agent submits it, and the submission settles on one of five outcomes: committed, unchanged, rejected, blocked, error. At this time, I decided that errors can't be overridden. Warnings block, but the person can force through with a reason "in their words", and that reason goes into the commit.

### Three Layers, Cheapest First
I am a software guy - I make things do stuff. I wish I was better with the security side of computers, but I generally rely on my colleagues to keep my code in line. I did try my best here and came up with several checks and balances. Will they work? Maybe.

Every submission runs through three layers of checks, cheapest first: `validate.sh` (the rules), then lint (`policy.json`, where each rule is `error`, `warn` or `off`), then a model review (`gpt-oss`). Each layer stops on an error, so the slow model only sees artefacts that already pass the rules.

The model can add findings, but it can never lower what validate or lint found. This is [Deterministic Code for an Agentic World](/posts/deterministic-code-for-an-agentic-world) again: boring checks first, with the model as a second, fallible guard. It looks for what the patterns miss: data leaving the page, fake logins, obfuscated code, meddling with other artefacts' storage and personal data. The reviewer reads the artefact as quoted data, and any text inside it that tries to instruct the reviewer is itself a reason to reject.

### Why Git Over a Database?
I wanted an easy-to-deploy system with robust change management. I set up a local repo (`voyagr` after the Voyager Golden Record - a famous human artefact). Each commit has a human attached to it and the commit messages record which model reviewed. The commit message is the permanent record and anything problematic can be rolled back easily.

We also have server-side logging in a local SQLite database. The submission history is pruned after 180 days, but the commits last as long as the repo does.

## Publishing and the Gallery
It wouldn't be a good LLM artefact solution if the artefacts weren't hosted. I set up a sync container which pulls down `voyagr` every five minutes (though we may shorten that interval once we start using artefacts more).

The job has some clever features:
  - A new commit is validated, gets a `catalog.json` and is swapped in by renaming a symlink.
  - A commit that fails validation is never published, and the last good one stays live.
  - It refuses to replace live artefacts with an empty tree.

nginx simply serves the local files directly. There is no backend. The site's root renders a gallery of all artefacts currently in the system.

HTML artefacts are rendered as you'd expect. Markdown files are opened in a shared viewer at `/md/`.

We overlay a helper widget in the top right of the screen. On hover it provides artefact metadata and a link back to the library. (You can suppress this via the artefact manifest settings.) An optional `theme.css` lets artefacts match the library's look, in light and dark mode.

The repo ships with a default artefact, the code fiddle. It shows the library button in the corner, and its own comments note that `eval()` is blocked by the CSP.

![The code fiddle artefact at artefacts.loft.hsimah.com/a/fiddle: HTML, CSS and JavaScript panes on the left, a live preview and console on the right, and the artichoke library button in the top-right corner](/assets/artechive-code-fiddle.jpg)
*The code fiddle that ships with artechive. The artichoke in the top-right corner is the library button.*

## Trade-Offs
This was primarily something for us to use at home on our private network. My wife and I are both software engineers and have enough technical ability to hopefully not cause a mess with this. I wanted to produce the simplest thing that works for two engineers who trust each other, with room to add more security later.

For simplicity I opted to use a shared `origin` for every artefact: easy to serve, but one artefact can read another's `localStorage`. The model review is the guard here.

It can take up to 5 minutes from commit to live. This is likely too long, but given we are using local models we are already opting into a slower pace of life.

The model review is fallible and slow (minutes on gpt-oss-120b). It's the last layer, not the only one.

## Future Work
I built this for me. If this sort of thing interests you, you are welcome to fork my repo and build on top of it. You cannot expect any support from me for this, and I cannot guarantee I won't make sweeping, breaking changes on a whim. I included [a prompt](https://github.com/hsimah-services/artechive/blob/main/docs/build-your-own.md) for anyone to get their agent to build something similar for themselves.

Some additional ideas I would like to work through eventually:
- Unique artefact types with custom renderers are a work in progress, for example rendering n8n workflow JSON definitions.
- A code snippet archive built on artechive: reusable code fragments that agents can pull in to save time and tokens.

The full source is mirrored on GitHub at [hsimah-services/artechive](https://github.com/hsimah-services/artechive); development happens locally on my self-hosted Forgejo instance.