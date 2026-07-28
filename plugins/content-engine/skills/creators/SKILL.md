---
name: creators
description: Find and mine LinkedIn creators whose strategy a client should copy. Use when the user says "find influencers for [client]", "who should [client] copy", "copy this person's strategy" with a LinkedIn profile link, "find creators like this person", "mine this creator", "creator research for [client]", or pastes a list of creator names/handles. Discovers creators by web-searching the client's space (or derives lookalikes from a pasted seed profile), scrapes each creator's LinkedIn via Apify, and presents their top-performing posts and strategy; the user selects what to copy and the skill compiles a complete client strategy at clients/<slug>/creators/. Supports quick (~50 posts) and deep (~500–1000 posts / 12 months with Story arc) depths. X/Twitter profile URLs belong to the x-creators skill, not this one. Strategy mining for content creation — NOT KOL outreach scoring.
---

# Creators

Mine creator strategies a client can copy. The pipeline: client context from
Virio → find creators (web search, a pasted link, or a pasted list) → scrape
each creator's LinkedIn via Apify → analyze → present top-performing posts
and the strategy read per creator → the user selects what to copy → compile
the complete copy-this strategy for the client. Light qualification only;
this skill never scores for outreach, builds tiers, or drafts outreach
messages.

This is a side door, like the graphic command — it never triggers the
posting pipeline, and the posting pipeline never triggers it.

## Data boundary — hard rules

- **This skill NEVER calls Supabase.** No corpus reads, no `execute_sql`, no
  exceptions, in any mode. The corpus tables belong to scout and the
  scheduled tasks — not to creator mining.
- **No fabrication.** Every metric on a card traces to a real API response.
  A field no source answered is written `[unverified]` — never estimated,
  never padded. This especially applies to follower counts, engagement
  rates, and "their best post": if you can't verify it, say so.
- Never write into the plugin directory. All output goes to the working
  folder (`clients/<slug>/creators/`).

## Presenting decisions — every STOP

The full content of a decision is presented IN THE CHAT, as plain markdown,
BEFORE the question is asked — the user must be able to read everything they
are deciding on without interacting with anything. Never hide the content
behind a card, a collapsed reveal, or the question widget's options (same
rule as the post skill's candidate presentation). Then ask with a PLAIN
question whose option labels are short handles only — "Approve as-is",
"Wider net", "A — <creator name>" — never the content itself. A question
asked without its content in the chat above it is a bug.

## Step 0 — mode + client

Detect the mode from the request, in this order:

If the request contains an `x.com/` or `twitter.com/` profile URL (and no
LinkedIn URL), stop and route to the `x-creators` skill
(`${CLAUDE_PLUGIN_ROOT}/skills/x-creators/SKILL.md`) — or run it if the
user confirms.

1. **Single-link (seed + lookalikes)** — the request contains a
   `linkedin.com/in/` URL → mine that seed profile first. If the request
   also asks for similar creators ("find more like them", "lookalike",
   "creators like this"), continue into lookalike discovery automatically;
   otherwise offer it after the seed's card is built. Default depth for
   single-link / "tell me their story" requests: **deep**.
2. **List** — the request contains a pasted list of creator names or handles
   (no profile URLs) → skip discovery. Resolve each name to a LinkedIn
   profile URL via web search (`<name> LinkedIn site:linkedin.com`), checking
   the headline against any context the user gave. Print the resolution
   table in the chat — name given, profile found, headline, URL — then ask
   for confirmation with short labels. **STOP: the user confirms before any
   mining.** Wrong-person mining wastes time on the wrong data.
3. **Discover** — neither → web-search discovery below.

Client: resolve from the request, **Virio first** — the client roster lives
in Virio, not the local folder. For a named client, check the Virio MCP
`content_publishers_list` (same rule as the client skill); treat local
`clients/<slug>/` folders as working copies, not the roster — a teammate's
machine may have none. If no client is named, pull the publisher list from
Virio, merge in any local `clients/` folders, present that as the choice,
and stop. Only when the Virio connector is unavailable does the local folder
list stand alone (say so when it happens). All output is client-scoped — the
same creator mined for two clients gets two cards, because "how to copy
this" is client-specific.

Division of labor, do not cross it: **Virio** resolves clients and supplies
their context (publishers, strategy, tone, ICP) — it is NEVER used to scrape
posts or profiles (its profile feed proved to be a stale cache). **Apify**
owns all LinkedIn scraping. **Web search** finds creators and resolves
names. **Supabase** is never called.

## Step 1 — ground on context.md

- **Discover mode requires `clients/<slug>/context.md`** — search angles
  derive from its ICP and Pillars, and the competitor filter derives from
  its Canon/ICP. If it's missing or stale, build it first via the client
  skill (read `${CLAUDE_PLUGIN_ROOT}/skills/client/SKILL.md` and follow it —
  it pulls the client's strategy, tone, and ICP from Virio content settings,
  so any Virio publisher works even with an empty local folder). Never
  web-guess an ICP to search on.
- **Single-link and list modes:** context.md is optional. If missing, warn
  in one line that competitor flagging and the "How to copy this" section
  will be generic, offer to build it via the client skill, and proceed if
  the user says go.

## Discover mode

### Search angles (STOP)

Derive 5–10 search angles from context.md — the niche, the buyer personas,
the problem spaces from ICP and Pillars. Not the client's brand name.

Print the full list in the chat as bullets, each with a one-line source
rationale ("from ICP persona: …", "from pillar: …"). Then ask approve /
edit with short option labels ("Approve as-is", "Niche-only", "Wider net")
— the angles themselves live in the chat above, never only inside the
options. STOP.

### Web-search discovery

Find the creators with web search (Exa / Brave / Perplexity / WebSearch —
whichever answers). Query shapes:

- "top LinkedIn creators <niche>" / "<niche> LinkedIn voices to follow"
- "<persona> thought leaders LinkedIn"
- "best LinkedIn accounts for <problem space>"
- `site:linkedin.com/in <niche keywords>`

Collect per creator: name, what they're known for, **LinkedIn profile URL**
(when a roundup doesn't link the profile, resolve it with
`<name> LinkedIn site:linkedin.com`), and the source that surfaced them.
Aim for 10–20 candidates before filtering.

Vocabulary guard: what discovery finds are **creators**, never "formats" or
"viral formats" — that's scout's word for its library specs.

### Hard filters (drop, and record every drop in the index's Dropped section)

- **Dedupe** by normalized name (lowercase, strip punctuation/emoji/
  credentials) and by LinkedIn profile URL.
- **Competitor**: the creator is, or works for, a company in the client's
  competitive set (from context.md Canon/ICP). Borderline calls are kept
  but flagged on the card.
- **Company pages**: people only — skip `/company/` URLs.
- **No verifiable profile URL** after a resolution attempt → dropped, noted.

(Activity is checked at mining time from the scraped pull — fewer than 5
posts in the last 90 days drops the creator to the index with a note, no
card.)

### Present creators (STOP)

Print the candidate table in the chat: name, what they're known for,
LinkedIn URL, why they're relevant to <client> (with the source that
surfaced them). Then ask which to mine, short labels (names only — the
evidence stays in the table above). Default shortlist: 5; more is fine —
just say it's one scrape run per creator. STOP.

## Single-link mode — seed + lookalikes

1. **Mine the seed first** (Mining section below) and build their card.
2. **Derive the seed's niche from their own scraped data** — dominant
   topics across their posts, headline/about language, who their content
   speaks to. Print the derived niche keywords in the chat.
3. **Lookalike discovery**: if the user asked for similar creators up
   front, run web-search discovery seeded with those keywords plus
   similarity queries — "LinkedIn creators like <seed name>", "<seed niche>
   top voices", `site:linkedin.com/in <seed niche>` — excluding the seed.
   If they didn't ask, offer it in one line after the seed's card
   ("Find lookalike creators in this niche?") and stop.
4. Lookalikes flow through the same filters, the same Present-creators
   STOP, and the same mining. The select-what-to-copy step then spans seed
   + lookalikes, and strategy.md says which patterns came from the seed vs
   the lookalikes.

## Depth choice (STOP)

Before mining, present cost estimates and ask:

| Depth | Pull | Approx cost | Card shape |
|---|---|---|---|
| **Quick** (default for discover/list) | ~50 posts | ~$0.10/creator at $2/1k | Recent-15, top-5, strategy read |
| **Deep** (default for single-link / "tell me their story") | ~500–1,000 posts or 12 months | ~$1–$2/creator | + Story arc |

Pricing confirmed 2026-07-27: harvestapi LinkedIn actors are **$2 per 1,000
posts** ($1.50 with Apify plan discounts), pay-per-result only. Confirm when
shortlist × depth exceeds ~$5 total. STOP.

## Mining — every mode converges here

`fetch-actor-details` once per session per actor before the first call.

### Quick — pinned actor `harvestapi/linkedin-post-search` (id `buIWk2uOUzTmcLsuB`)

```json
{"authorUrls": ["https://www.linkedin.com/in/<creator>/"],
 "maxPosts": 50, "profileScraperMode": "main"}
```

Two validated gotchas (2026-07-22), do not regress:

- **Do NOT pass `sortBy` or `postedLimit` with `authorUrls`** — the run
  succeeds but returns 0 items. Author feeds come back recent-first; sort
  client-side on the returned dates if needed.
- `profileScraperMode: "main"` embeds the FULL author profile in every post
  item (~50KB each). Never read the dataset raw — fetch with projected
  fields: one call with `limit: 1` and
  `fields: "author.name,author.headline,author.followerCount,author.about,author.location.linkedinText"`
  for the profile, then one call with
  `fields: "linkedinUrl,content,postedAt.date,engagement.likes,engagement.comments,engagement.shares,type"`
  for the posts.

### Deep — profile via post-search + posts via `harvestapi/linkedin-profile-posts` (id `A3cAPGpwBEG8RJwse`)

Validated 2026-07-27: `linkedin-profile-posts` is the right actor for
author-only deep scrapes (`targetUrls`, `maxPosts`, same $2/1k pricing).
Its `short`/`full` profile modes do **not** return `followerCount` —
so deep pulls always do a one-post profile fetch first:

1. **Profile (one item):** `harvestapi/linkedin-post-search` with
   `authorUrls`, `maxPosts: 1`, `profileScraperMode: "main"`, projected
   author fields only (same gotchas as quick).
2. **Posts:** `harvestapi/linkedin-profile-posts`:

```json
{"targetUrls": ["https://www.linkedin.com/in/<creator>/"],
 "maxPosts": 500,
 "profileScraperMode": "short",
 "includeReposts": false}
```

`maxPosts: 0` scrapes all available posts — only use when the user
explicitly asks for full history, and state the cost risk first.
Deep default is 500; raise to 1000 or a `postedLimitDate` 12-month window
when asked.

### Staging + summarize (required for deep; optional for quick)

Deep pulls never enter chat raw:

1. Stage posts to `clients/<slug>/creators/.data/<creator-slug>.json`
2. Run:

```bash
python3 content-agent/scripts/creator-summarize/summarize.py \
  --platform linkedin \
  --input clients/<slug>/creators/.data/<creator-slug>.json \
  --out clients/<slug>/creators/.data/<creator-slug>.summary.json
```

3. Read the summary + `winners_full_text` only.

### Per creator, from that pull / summary

1. **Profile** — `author.followerCount` (live, from the main-mode one-shot),
   `author.headline`, `author.about`, `author.location.linkedinText`,
   current company from `author.experience` if needed. Any field the scrape
   doesn't return → web-search fallback, else `[unverified]`.
2. **15 most recent posts** — the newest 15: URL, full text, date, likes,
   comments, shares. The hook is the first line of `content`. Skip rows
   with empty `content`. (Apify reports `likes`, which undercount
   LinkedIn's full reaction total — say so once on the card.)
3. **Top-performing posts (up to 5)** — top of the full pull by total
   engagement (likes + comments + shares). Flag any post ≥ 2× the
   creator's median as an outlier. State the window plainly ("top of their
   last 50 posts" / "top of deep 500-post pull"). If engagement is uniform
   across the pull, say so. Never pad.
4. **Story arc** — deep only, from the summary: eras by quarter, inflection
   posts, engagement trend, formats tried/kept/dropped, all-time greatest
   hits. Follower growth over time is NOT in the scrape — do not invent it.

## Card score — computed from the scraped pull

A light /10 on each card, from real data only: consistency 0–4 (outlier
posts in the pull), engagement 0–3 (median total engagement ÷ followers;
`[unverified]` rate when followers are missing), activity 0–2 (posts/week),
relevance 0–1 (overlap with the client's pillars). A sort order for the
roster, not a scoring product.

## Strategy read

Each card derives, from the scraped pull only: cadence (posts/week from the
pull dates), format mix (text/image/video/document split from the post
items), hook patterns (quote 2–3 verbatim opening lines and name the
pattern), pillars (the topics they actually post about), tone, CTA habits,
and the outliers-vs-baseline delta — what their top posts do that their
median post doesn't. Deep cards put the **Story arc** section (from the
summary script) above this Strategy read. Then "How to copy this for
<client>": which patterns transfer to the client's voice and pillars, what
NOT to copy, mapped to the client's actual pillar names from context.md.

## Output

- One card per creator: `clients/<slug>/creators/<creator-slug>.md` per
  `references/creator-card-template.md`. Creator slug = kebab-case full
  name; on collision, append the LinkedIn username.
- Update `clients/<slug>/creators/index.md` per
  `references/creator-index-template.md` — roster table, Dropped section,
  strategy pointer, handoffs log.
- Save via `run-log` so every file carries its provenance header — the
  `command`/`skills`/`plugins`/`connectors` fields come from the telemetry
  resolver, never from memory.
- Re-mining a creator who already has a card: show a diff summary and ask
  before overwriting — same rule as context.md.
- In chat, present the compact summary table only. Full post texts live on
  the cards, not in chat.

## Budget

State the cost estimate at the depth STOP ($2/1k posts on harvestapi). Quick
default is one 50-post run per creator; deep is one profile one-shot + one
profile-posts run. `fetch-actor-details` once per session per actor. If a
shortlist exceeds ~10 creators, say how many runs it will take and confirm
before proceeding.

## Degradation order

Never pretend a down source didn't matter; every card states what was
skipped.

1. **Virio down** → client resolution falls back to local `clients/`
   folders (say so); context.md builds are unavailable — single-link/list
   modes proceed with the generic-warning path, discover mode needs an
   existing context.md.
2. **Web search down** → discover mode and lookalikes are unavailable; say
   so. Single-link and list modes still work (list-mode resolution needs at
   least one working search tool).
3. **Apify down** → there is nothing verifiable to scrape. Offer exactly
   two options: stop and retry later, or produce profile-stub cards from
   web search only, with every metric `[unverified]` and no posts. Never
   fabricate a recent-15 or top-posts list.

## Select what to copy (STOP)

After cards are saved, print the selectable menu in the chat: the carded
creators with scores, each creator's top posts (hook, engagement, URL), and
the named patterns worth copying (hook styles, cadence, formats, CTA
habits) — everything pickable, visible in the chat. Then ask what to copy
into the client's strategy. The user picks any mix of:

- **whole creators** — their full playbook,
- **specific posts** — rows from the recent-15 and top-posts tables,
- **specific patterns** — a hook style, a cadence, a format, a CTA habit.

STOP — the user selects. "Nothing yet" exits cleanly with the cards on disk.

## Compile the client strategy

Turn the selection into one deliverable:
`clients/<slug>/creators/strategy.md` per
`references/creator-strategy-template.md` — the complete copy-this strategy:

- **Post strategy** — each chosen pattern mapped to the client's actual
  pillars and voice rules from context.md: what we're copying, from whom
  (seed vs lookalike, when the run had a seed), why it fits, and what we're
  explicitly NOT copying (off-voice, off-ICP, breaks a Canon constraint).
- **Posting schedule** — a concrete weekly grid reconciling the chosen
  creators' cadence with the client's own cadence from context.md. Never
  prescribe a creator's volume the client can't sustain (a daily
  solopreneur's schedule is not a 3-posts/week B2B client's schedule).
- **Example posts** — the selected winners, full text verbatim, each
  annotated with the one transferable move.
- **Library of posts to copy** — one table of every selected post: hook,
  creator, engagement, URL, what to steal from it.

Save via `run-log`; link it from the roster index. Re-compiling an existing
strategy.md: show a diff summary and ask first — same rule as the cards.

## Handoffs — offers, never auto-run

After the strategy doc (or instead of it, if the user picked nothing),
offer as a plain question:

1. **Compile <creator> into a reusable style profile** — copy the card's
   full-text winning posts into `styles/<creator-slug>/examples/` and run
   the copy-post `style-library` skill to compile `profile.md`.
2. **Turn their winners into format specs** — run the scout skill
   (`${CLAUDE_PLUGIN_ROOT}/skills/scout/SKILL.md`) to deconstruct chosen
   post URLs into specs for `content-library/virio/<lane>/` (never
   Emerging).
3. **Draft in their style for <client>** — run copy-post with a winning
   post as the example, guided by strategy.md.
4. **Mine more creators / refresh a card** — rerun this skill.

"None" exits cleanly.

## Rules

- Stop at every marked decision point — search angles, present-creators
  pick, list-mode resolution, depth choice, lookalike offer,
  select-what-to-copy, card/strategy overwrite. The user chooses; you
  recommend. Every stop follows "Presenting decisions": content in the chat
  first, short-label question second.
- Platform guard: `x.com` / `twitter.com` profile URLs → `x-creators` skill.
- No pipeline coupling: never trigger the post orchestrator, and never let
  a card substitute for a format spec or a style profile — it feeds them.
- Purpose guard: if the user asks for outreach scoring, tiers, or outreach
  messages, say that's out of scope here and keep to strategy mining.
