---
title: [artechive] A Self-Hosted Archive for Agent Artefacts
date: 2026-12-21
description: Any agent in the house can keep a small page it made - checked by scripts, lint and a local model, committed to git and served by nginx
---

## Opening / hook

- Agents make lots of small, useful pages: a tip calculator, a mirrored teleprompter, a code fiddle, an explainer. Most of them are lost in the chat history once the conversation ends.
- Semi-persistent, updateable, shareable artefacts are a common feature now. All the big boys are doing it.
- I helped design and build the backend for our internal artefacts at work, so I know the feature set well. I thought it would be nice to have a self-hosted version.
- What it is: artechive keeps agent-made artefacts at `artefacts.loft.hsimah.com`. It's for my wife and me, both software engineers, and it's reachable only on the LAN and over Tailscale.
- Claude and I built it. This post is about the design and features, not how it was built.
- Thesis: any agent, any model, can keep a page. Deterministic checks guard the door, git keeps the history and nginx just hands out files.
- The name: artefact archive = artechive. "The logo is an artichoke, for fun."

![The artechive logo: a pixel-art artichoke](/assets/artechive-logo.svg)
*Artefact archive, artechive, artichoke.*

- Supporting cast, in the spacedog millennial branding:
  - `voyagr`: the repo the artefacts live in, named after the Voyager Golden Record.
  - `diggr`: the bot that commits to it ("just a dog related term").
  - `kennl`: our self-hosted Forgejo.

## Where It Sits in The Loft

- Runs on `space-needle` as three containers: `artechive` (nginx), `artechive-intake` and `artechive-sync`.
- [Mushr's](/posts/mushr) Caddy route covers LAN and Tailscale only, never the tunnel.
- Hosts and services the blog hasn't covered yet need a line each:
  - `kennl`: Forgejo on `space-needle`, with its Actions runner on `helarctos`.
  - `helarctos`: our local LLM server, a Minisforum MS-S1 MAX (Ryzen AI Max+ 395, 128 GB unified memory). It runs llama-swap with gpt-oss-120b, Qwen and a few others. Named for the sun bear genus.
  - `sputnik`: Open WebUI and n8n, using llama-swap's models.
- Unlike the rest of [The Loft](/posts/my-home-lab), artechive's containers are defined in their own repo. `loft-ctl` can't run those yet, so deploys are manual: check out a release tag and `docker compose up`.
- The flow, from the README:

  ```text
  agent ──MCP──▶ artechive-intake ──validate, lint, review──▶ commit to voyagr main
                                                                     │
  browser ◀── nginx (artechive) ◀── artechive-sync (pulls every 5 min, validates, swaps in)
  ```

## Making an Artefact

- Walk through the screenshot. In Open WebUI (we use gpt-oss, but the model is selectable): "make a small tip calculator for artechive and preview it".
  - `get_rules` → builds the page → `preview_artefact` → a private preview URL.
  - "looks good commit it" → `submit_artefact` → `get_submission` twice → committed and live at `/a/tip-calculator/`.

![Open WebUI on the left, where the model calls artechive's tools to build, preview and commit a tip calculator. On the right, the committed tip calculator is open in the browser at artefacts.loft.hsimah.com](/assets/artechive-tip-calculator.jpg)
*Two prompts, from "make a small tip calculator" to a live page.*

- "The point is any model can be used, even Claude Code."
  - The intake skill (`artefact-intake`) tells an agent how to do it. The MCP server is the way in, and `scripts/artechive` (curl and jq) covers agents without MCP, like pi.
  - The `/agents/` page and `/llms.txt` have the setup for each harness.
- What makes an artefact (keep this short):
  - One folder, one slug, one entry file (`index.html`, `index.md` or `workflow.json`), plus an `artefact.json` describing it.
  - Self-contained: no CDNs and no fetching other hosts. The Content-Security-Policy enforces it, so "a CDN link simply won't work".
  - Slugs are permanent URLs. A deleted slug is retired for good and answers 410.
  - Every artefact shares one origin, so `localStorage.clear()` would wipe everyone's data. Lint warns about it.

## MCP and Intake

- Seven tools: `get_rules`, `preview_artefact`, `submit_artefact`, `get_submission`, `list_artefacts`, `get_artefact` and `delete_artefact`. There's a REST mirror of the same routes.
- Auth: each of us makes our own Forgejo token with only the `read:user` scope.
  - Only users with write access to `voyagr` can submit. `diggr` commits, with the submitter as the author.
  - Gotcha worth sharing: a Forgejo token limited to "Specific repositories" drops the bot's admin access, so every submission failed with "Only admins can query all permissions…". Leave it on **All**.
- Preview: runs the rule checks and lint, then serves the page at an unguessable URL for an hour. Nothing is committed.
- Submissions settle in one of five outcomes: committed, unchanged, rejected, blocked, error.
  - Errors can't be overridden. Warnings block, but the person can force through with a reason "in their words", and that reason goes into the commit.

### Three Layers, Cheapest First

- `validate.sh` (the rules) → lint (`policy.json`, where each rule is `error`, `warn` or `off`) → model review (gpt-oss-120b on `helarctos`).
- Each layer stops on an error, so the slow model only sees artefacts that already pass the rules.
- "The model can add findings but can never lower what validate or lint found."
  - This is [Deterministic Code for an Agentic World](/posts/deterministic-code-for-an-agentic-world) again: boring checks first, the model as "a second, fallible guard".
- What the model looks for that patterns miss: data leaving the page, fake logins, obfuscated code, meddling with other artefacts' storage, personal data.
- The reviewer reads the artefact as quoted data. Text inside it that tries to instruct the reviewer is itself a reason to reject.

### Why Git Over a Database?

- Every artefact is a commit in `voyagr`: who submitted it, what each check said and which model reviewed it.
- "The commit message is the permanent record." The SQLite submission history is pruned after 180 days, but the commits last as long as the repo does.
- History and rollback come for free.

## Publishing and the Gallery

- `artechive-sync` checks `voyagr`'s `main` every 5 minutes. A new commit is validated, gets a `catalog.json` and is swapped in by renaming a symlink.
  - A commit that fails validation is never published, and the last good one stays live.
  - It refuses to replace live artefacts with an empty tree.
  - Similar to the pull model in [Pawst](/posts/pawst): nothing pushes into the serving container.
- "There is no backend for artefacts: nginx only hands out files."
- The gallery at `/`: a searchable catalog in the logo's palette.
- Markdown artefacts open in a shared viewer at `/md/`.
- The library button: nginx injects a small artichoke button into the top-right corner of every page, with a link back to the gallery and the artefact's details.
  - Hence the rule "keep the top-right corner clear".
- The repo ships with a default artefact, the code fiddle. It shows the library button in the corner, and its own comments note that `eval()` is blocked by the CSP.

![The code fiddle artefact at artefacts.loft.hsimah.com/a/fiddle: HTML, CSS and JavaScript panes on the left, a live preview and console on the right, and the artichoke library button in the top-right corner](/assets/artechive-code-fiddle.jpg)
*The code fiddle that ships with artechive. The artichoke in the top-right corner is the library button.*
- An optional `theme.css` lets artefacts match the library's look, in light and dark mode.

## Trade-Offs

- The trust model: "the simplest thing that works for two engineers who trust each other, with room to tighten later."
- One shared origin for every artefact: simple to serve, but one artefact can read another's `localStorage`. The model review is the guard here.
- Up to 5 minutes from commit to live.
- The model review is fallible and slow (minutes on gpt-oss-120b). It's the last layer, not the only one.
- Deploys are manual until `loft-ctl` can run services from other repos.

## Future Work

- Unique artefact types with custom renderers are a work in progress, for example rendering n8n workflow JSON definitions.
- A code snippet archive built on artechive: reusable code fragments that agents can pull in "to save time and tokens".
- `loft-ctl` running services from other repos, so artechive deploys like everything else.
- Final line: "The full source is mirrored on GitHub at [hsimah-services/artechive](https://github.com/hsimah-services/artechive); development happens on `kennl`."

## Open questions

- Readers can't open `artefacts.loft.hsimah.com` (LAN and Tailscale only). Should the post say so where the URLs first appear?
