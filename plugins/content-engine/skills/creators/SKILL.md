---
name: creators
description: Find and mine LinkedIn creators whose strategy a client should copy. Use when the user says "find influencers for [client]", "who should [client] copy", "copy this person's strategy" with a LinkedIn profile link, "mine this creator", "creator research for [client]", or pastes a list of creator names/handles. Discovers creators via Apify LinkedIn keyword search (or skips discovery when given a link or list), then for each creator mines their 15 most recent posts and top viral posts, ranks lightly by consistency and engagement rate, and writes per-creator strategy cards to clients/<slug>/creators/ for the copy-post and scout machinery to consume. Strategy mining for content creation — NOT KOL outreach scoring.
---

# Creators

Mine creator strategies a client can copy. For each creator: their 15 most
recent posts, their top viral posts, and a strategy read (cadence, formats,
hooks, pillars) grounded in real scraped data — plus a client-specific "how to
copy this" section. Light qualification only; this skill never scores for
outreach, builds tiers, or drafts outreach messages.

This is a side door, like the graphic command — it never triggers the posting
pipeline, and the posting pipeline never triggers it.

## Data boundary — hard rules

- **This skill NEVER calls Supabase.** No corpus reads, no `execute_sql`, no
  exceptions, in any mode. The corpus (`viral_posts_all`, `outlier`,
  `viral_posts`, `abm_posts`) belongs to scout and the scheduled tasks — not
  to creator mining. All discovery and scraping is Apify; web search covers
  name resolution and profile gaps.
- **No fabrication.** Every metric on a card traces to a real API response.
  A field no source answered is written `[unverified]` —
  never estimated, never padded. This especially applies to follower counts,
  engagement rates, and "their best post": if you can't verify it, say so.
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

1. **Single-link** — the request contains one or more `linkedin.com/in/` URLs
   → skip discovery, mine those profiles.
2. **List** — the request contains a pasted list of creator names or handles
   (no profile URLs) → skip discovery. Resolve each name to a LinkedIn
   profile URL via web search (`<name> LinkedIn site:linkedin.com`), checking
   the headline against any context the user gave. Print the resolution
   table in the chat — name given, profile found, headline, URL — then ask
   for confirmation with short labels. **STOP: the user confirms before any
   mining.** Wrong-person mining wastes the whole budget.
3. **Discover** — neither → run the full discovery pipeline below.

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
owns all discovery and scraping. **Supabase** is never called.

## Step 1 — ground on context.md

- **Discover mode requires `clients/<slug>/context.md`** — niche keywords
  derive from its ICP and Pillars, and the competitor filter derives from its
  Canon/ICP. If it's missing or stale, build it first via the client skill
  (read `${CLAUDE_PLUGIN_ROOT}/skills/client/SKILL.md` and follow it — it
  pulls the client's strategy, tone, and ICP from Virio content settings, so
  any Virio publisher works even with an empty local folder). Never web-guess
  an ICP to search on.
- **Single-link and list modes:** context.md is optional. If missing, warn in
  one line that competitor flagging and the "How to copy this" section will be
  generic, offer to build it via the client skill, and proceed if the user
  says go.

## Discover mode

### Keywords (STOP)

Derive 5–10 niche keywords from context.md — category terms, buyer language,
named problem spaces from ICP and Pillars. Not the client's brand name.
These are plain LinkedIn search-bar terms: phrase them the way a person in
the niche would search ("event marketing ROI", "field marketing"), not as
tags or booleans.

Print the full keyword list in the chat as a bulleted list, each term with a
one-line source rationale ("from ICP persona: …", "from pillar: …"). Then ask approve / edit with short option labels
("Approve as-is", "Niche-only", "Wider net") — the keywords themselves live
in the chat above, never only inside the options. STOP.

### Apify discovery

Pinned actor: `harvestapi/linkedin-post-search` (id `buIWk2uOUzTmcLsuB`).
Check the input schema with `fetch-actor-details` before the first call of
the session. Run the approved keywords as searches:

```json
{"searchQueries": ["<kw1>", "<kw2>", "<kw3>", "<kw4>"], "maxPosts": 15,
 "postedLimit": "month", "sortBy": "relevance", "profileScraperMode": "short"}
```

(`sortBy`/`postedLimit` are fine with `searchQueries` — the 0-items gotcha
below applies only to `authorUrls`.)

Max 3 discovery runs, maxItems ≤ 50 each. Group results by author. Keep
authors with **≥ 2 posts clearing 300+ likes** in the window — relevance
sort applies no engagement filter, so apply the floor strictly, and one
strong post is a fluke, not a strategy source.

Vocabulary guard: what discovery finds are **creators**, never "formats" or
"viral formats" — that's scout's word for its library specs. Say "found N
creators," never "pulled N viral formats."

### Hard filters (drop, and record every drop in the index's Dropped section)

- **Dedupe** by normalized name (lowercase, strip punctuation/emoji/
  credentials) and by LinkedIn profile URL, across all search results.
- **Inactive**: checked at mining time from the pulled sample — fewer than 5
  posts in the last 90 days drops the creator (noted in the index, no card).
- **Competitor**: the creator is, or works for, a company in the client's
  competitive set (from context.md Canon/ICP) — match against headline and
  company strings. Borderline calls are kept but flagged on the card.
- **Company pages**: people only — skip `/company/` author URLs and
  non-person author types.

### Rank and pick (STOP)

Light ranking — a sort order, not a scoring product. Score /10:

- **Consistency 0–4** — posts clearing the 300-like floor in the search
  window (4 = 4+)
- **Engagement 0–3** — median likes across their matching posts; ÷ followers
  when a follower count is known, otherwise mark the rate `[unverified]`
- **Activity 0–2** — how recent and dense their matching posts are
- **Relevance 0–1** — keyword/pillar overlap in their matching posts

Print the ranked longlist in the chat as one markdown table: rank, name,
headline, matching posts, posts over the floor, median likes, latest post
date. Then ask which to shortlist with short option labels (names only —
the evidence stays in the table above). The user picks the shortlist —
**default 5** (mining budget). More than 8 requires an explicit budget
warning and confirmation. STOP.

## Mining — every mode converges here

One Apify run covers the profile, the recent posts, AND the viral sample —
pinned actor `harvestapi/linkedin-post-search`, batching ≤ 2 creators per
run (2 × 25 posts stays under the 50-item cap):

```json
{"authorUrls": ["https://www.linkedin.com/in/<a>/", "https://www.linkedin.com/in/<b>/"],
 "maxPosts": 25, "profileScraperMode": "main"}
```

Two validated gotchas (2026-07-22), do not regress:

- **Do NOT pass `sortBy` or `postedLimit` with `authorUrls`** — the run
  succeeds but returns 0 items. Author feeds come back recent-first; sort
  client-side on the returned dates if needed.
- `profileScraperMode: "main"` embeds the FULL author profile in every post
  item (~50KB each). Never read the dataset raw — fetch with projected
  fields: one call with `limit: 1` and
  `fields: "author.name,author.headline,author.followerCount,author.about,author.location.linkedinText"`
  per creator for the profile, then one call with
  `fields: "linkedinUrl,content,postedAt.date,engagement.likes,engagement.comments,engagement.shares,type"`
  for the posts.

Per shortlisted creator, from that run:

1. **Profile** — `author.followerCount` (live), `author.headline`,
   `author.about`, `author.location.linkedinText`, current company from
   `author.experience` if needed. Any field the scrape doesn't return →
   web-search fallback, else `[unverified]`.
2. **15 most recent posts** — the newest 15 of the 25-post sample: URL, full
   text, date, likes, comments, shares. The hook is the first line of
   `content`. Skip rows with empty `content`.

   Apify reports `likes`, which undercount LinkedIn's full reaction total —
   say so once on the card, and never mix like-counts with any other
   engagement figure in one stat.
3. **Top viral posts (up to 5)** — computed from the same 25-post sample:
   top 5 by total engagement (likes + comments + shares). Flag any post
   ≥ 2× the creator's own sample median as an outlier. Label the section
   honestly: this is sample-relative ("their best of the last 25 posts"),
   not an all-time-history claim. If the sample shows no spread — every
   post near the median — say "no outliers in the sample; engagement is
   uniform." Never pad.

## Strategy read

Each card derives, from the mined sample only: cadence (posts/week from the
sample dates), format mix (text/image/video/document split from the post
items), hook patterns (quote 2–3 verbatim
opening lines and name the pattern), pillars (the topics they actually post
about), tone, CTA habits, and the outliers-vs-baseline delta — what their
viral posts do that their median post doesn't. Then "How to copy this for
<client>": which patterns transfer to the client's voice and pillars, what
NOT to copy, mapped to the client's actual pillar names from context.md.

## Output

- One card per creator: `clients/<slug>/creators/<creator-slug>.md` per
  `references/creator-card-template.md`. Creator slug = kebab-case full name;
  on collision, append the LinkedIn username.
- Update `clients/<slug>/creators/index.md` per
  `references/creator-index-template.md` — roster table, Dropped section,
  handoffs log.
- Save via `run-log` so every file carries its provenance header — the
  `command`/`skills`/`plugins`/`connectors` fields come from the telemetry
  resolver, never from memory.
- Re-mining a creator who already has a card: show a diff summary and ask
  before overwriting — same rule as context.md.
- In chat, present the compact summary table only. Full post texts live on
  the cards, not in chat.

## Budget

- Apify: ≤ 8 actor runs per session total (≤ 3 discovery + mining runs at
  ≤ 2 creators each), maxItems ≤ 50 each, `fetch-actor-details` once per
  session before the first call. If the shortlist would blow the budget,
  STOP and ask — split across sessions or shrink the list.

## Degradation order

Never pretend a down source didn't matter; every card states what was
skipped.

1. **Virio down** → client resolution falls back to local `clients/`
   folders (say so); context.md builds are unavailable — single-link/list
   modes proceed with the generic-warning path, discover mode needs an
   existing context.md.
2. **Apify down** → there is nothing verifiable to scrape. Offer exactly
   two options: stop and retry later, or produce profile-stub cards from
   web search only, with every metric `[unverified]` and no posts. Never
   fabricate a recent-15 or viral list.

## Select what to copy (STOP)

After cards are saved, print the selectable menu in the chat: the carded
creators with scores, each creator's top posts (hook, engagement, URL), and
the named patterns worth copying (hook styles, cadence, formats, CTA
habits) — everything pickable, visible in the chat. Then ask what to copy
into the client's strategy. The user picks any mix of:

- **whole creators** — their full playbook,
- **specific posts** — rows from the recent-15 and top-viral tables,
- **specific patterns** — a hook style, a cadence, a format, a CTA habit.

STOP — the user selects. "Nothing yet" exits cleanly with the cards on disk.

## Compile the client strategy

Turn the selection into one deliverable:
`clients/<slug>/creators/strategy.md` per
`references/creator-strategy-template.md` — the complete copy-this strategy:

- **Post strategy** — each chosen pattern mapped to the client's actual
  pillars and voice rules from context.md: what we're copying, from whom,
  why it fits, and what we're explicitly NOT copying (off-voice, off-ICP,
  breaks a Canon constraint).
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
   full-text winning posts into `styles/<creator-slug>/examples/` and run the
   copy-post `style-library` skill to compile `profile.md`.
2. **Turn their winners into format specs** — run the scout skill
   (`${CLAUDE_PLUGIN_ROOT}/skills/scout/SKILL.md`) to deconstruct chosen post
   URLs into specs for `content-library/virio/<lane>/` (never Emerging).
3. **Draft in their style for <client>** — run copy-post with a winning post
   as the example, guided by strategy.md.
4. **Mine more creators / refresh a card** — rerun this skill.

"None" exits cleanly.

## Rules

- Stop at every marked decision point — keywords, longlist pick, list-mode
  resolution, select-what-to-copy, card/strategy overwrite. The user
  chooses; you recommend. Every stop follows "Presenting decisions": content
  in the chat first, short-label question second.
- No pipeline coupling: never trigger the post orchestrator, and never let a
  card substitute for a format spec or a style profile — it feeds them.
- Purpose guard: if the user asks for outreach scoring, tiers, or outreach
  messages, say that's out of scope here and keep to strategy mining.
