---
name: x-creators
description: Find and mine X (Twitter) creators whose strategy a client should copy. Use when the user says "copy this person's X strategy", "mine this X profile", "find X creators for [client]", "who should [client] copy on Twitter/X", pastes an x.com or twitter.com profile URL, or pastes a list of X handles. Discovers creators by web-searching the client's space (or derives lookalikes from a pasted seed), scrapes each creator via Apify (apidojo/twitter-profile-scraper), and presents top-performing posts plus a strategy read; the user selects what to copy and the skill compiles a complete client strategy at clients/{slug}/x-creators/. Supports quick (~100 posts) and deep (12-month / ~1000 posts with Story arc) depths. Strategy mining is for content creation, NOT outreach scoring. LinkedIn profiles belong to the creators skill, not this one.
---

# X Creators

Mine X creator strategies a client can copy. The pipeline: client context
from Virio → find creators (web search, a pasted x.com link, or a pasted
list of handles) → scrape each creator via Apify → analyze → present
top-performing posts and the strategy read per creator → the user selects
what to copy → compile the complete copy-this strategy for the client.

This is a side door — it never triggers the posting pipeline, and the
posting pipeline never triggers it. LinkedIn profile URLs route to the
`creators` skill (`${CLAUDE_PLUGIN_ROOT}/skills/creators/SKILL.md`), not here.

## Data boundary — hard rules

- **This skill NEVER calls Supabase.** No corpus reads, no `execute_sql`.
- **No fabrication.** Every metric on a card traces to a real API response.
  A field no source answered is written `[unverified]` — never estimated,
  never padded. This especially applies to follower counts (the X actor
  often omits `author.followers`), engagement rates, and "their best post".
- Never write into the plugin directory. All output goes to
  `clients/<slug>/x-creators/`.
- **Deep pulls never enter chat raw.** Stage the dataset to
  `clients/<slug>/x-creators/.data/<handle>.json`, run the summarize script,
  and read only the `.summary.json` plus winner full texts into context.

## Presenting decisions — every STOP

The full content of a decision is presented IN THE CHAT, as plain markdown,
BEFORE the question is asked. Then ask with a PLAIN question whose option
labels are short handles only. A question asked without its content in the
chat above it is a bug.

## Step 0 — mode + client

Detect the mode from the request, in this order:

1. **Single-link (seed + lookalikes)** — the request contains an
   `x.com/<handle>` or `twitter.com/<handle>` profile URL (not a
   `/status/` post URL) → mine that seed first. If the request also asks
   for similar creators, continue into lookalike discovery; otherwise
   offer it after the seed's card is built. Default depth for
   single-link / "tell me their story" requests: **deep**.
2. **List** — pasted X handles or names (no profile URLs) → skip discovery.
   Resolve each to an x.com URL via web search if needed. Print the
   resolution table (handle given, profile found, bio snippet, URL), then
   **STOP for confirmation** before mining.
3. **Discover** — neither → web-search discovery below. Default depth for
   discover/list shortlists: **quick**.

If the request contains a `linkedin.com/in/` URL, stop and point the user
at `/content-engine:creators` (or run that skill if they confirm).

Client: resolve from the request, **Virio first** — same rule as creators.
`content_publishers_list` for named clients; local `clients/<slug>/` as
working copies. If no client is named, present the Virio + local roster and
stop. All output is client-scoped.

Division of labor: **Virio** resolves clients and supplies context — never
scrapes X. **Apify** owns all X scraping. **Web search** finds creators and
resolves handles. **Supabase** is never called.

## Step 1 — ground on context.md

- **Discover mode requires `clients/<slug>/context.md`.** If missing, build
  via the client skill first. Never web-guess an ICP.
- **Single-link and list modes:** context.md optional. Warn that competitor
  flagging and "How to copy this" will be generic if missing; offer to
  build it; proceed if the user says go.

## Discover mode

### Search angles (STOP)

Derive 5–10 search angles from context.md. Print them with one-line
rationales, then ask approve / edit with short labels. STOP.

### Web-search discovery

Query shapes:

- "top Twitter / X creators <niche>"
- "<persona> thought leaders Twitter"
- "best X accounts for <problem space>"
- `site:x.com <niche keywords>`

Collect per creator: name, @handle, what they're known for, profile URL,
source that surfaced them. Aim for 10–20 candidates before filtering.

### Hard filters

- Dedupe by normalized handle and profile URL.
- Competitor: creator is/works for a company in the client's competitive set.
- No verifiable profile URL after resolution → dropped.
- Activity checked at mining time: fewer than 5 original (non-RT) posts in
  the last 90 days → index note, no card.

### Present creators (STOP)

Print the candidate table, then ask which to mine (names/handles only).
Default shortlist: 5. STOP.

## Depth choice (STOP)

Before mining, present cost estimates and ask:

| Depth | Pull | Approx cost (paid Apify plan) | Card shape |
|---|---|---|---|
| **Quick** | ~100 posts | ~$0.04/creator ($0.016 + 60 × $0.0004) | Recent-15, top-5, strategy read |
| **Deep** | 12 months or ~1,000 posts | ~$0.40/creator; full ~3,200-post history ~$1.28 | + Story arc |

Defaults: deep for single-link / "tell me their story"; quick for
discover/list shortlists. Confirm when shortlist × depth exceeds ~$2 total.
STOP.

## Single-link mode — seed + lookalikes

1. Mine the seed at the chosen depth and build their card.
2. Derive niche keywords from the scraped posts + bio. Print them.
3. Lookalike discovery if requested (or offer after the card). Same filters,
   same present-creators STOP, same mining. strategy.md says which patterns
   came from the seed vs lookalikes.

## Mining — every mode converges here

Default actor: `apidojo/twitter-profile-scraper` (id `dy7gIgPRMhrOrfW0f`).
`fetch-actor-details` once per session before the first call.

Keep this actor as the default route. If the user explicitly asks for Xquik,
needs rich normalized output, or requests public audience context, read
`references/xquik-actors.md` before any Actor call. That reference adds both
Xquik routes without replacing this default.

Validated input shape (2026-07-27 spike — do not regress):

```json
{
  "twitterHandles": ["<handle without @>"],
  "maxItems": 100,
  "getReplies": false,
  "getAboutData": false
}
```

- Quick: `maxItems: 100`. Deep: `maxItems: 1000` (or 3200 for full history
  if the user asks). Prefer `twitterHandles` over `startUrls`.
- **Do NOT enable `getReplies`** for strategy mining — it charges a separate
  reply-query event per tweet and floods the dataset with other people's
  replies. We only want the author's timeline.
- `getAboutData: true` adds account metadata (~$0.002) but does **not**
  return `author.followers` (validated). Leave it false unless the user
  wants creation-date / username-history metadata.
- **Wait for `SUCCEEDED`.** `waitForFinish` can return while status is still
  `READY`/`RUNNING`. Poll the run until `SUCCEEDED` (or failed) before
  reading the dataset.

### Validated output fields (2026-07-27)

Per item:

- Identity: `id`, `url`, `twitterUrl`, `createdAt`, `type` (`tweet`)
- Text: `fullText` (prefer) or `text`
- Engagement: `likeCount`, `retweetCount`, `replyCount`, `quoteCount`,
  `bookmarkCount`, `viewCount`
- Flags: `isRetweet`, `isQuote`, `isReply`, `conversationId`
- Author (embedded): `author.userName`, `author.name`,
  `author.description`, `author.isBlueVerified`, `author.isVerified`
  — **`author.followers` is often absent** → `[unverified]` + web-search
  fallback

### X-specific handling

- **Exclude pure retweets** (`isRetweet: true`) from strategy stats, recent-15,
  and winners. Count them in the metrics snapshot only as "RT volume".
- **Keep quote-tweets** (`isQuote: true`) — they are original commentary.
- **Replies** (`isReply: true`) stay in the pull for cadence/context but do
  not count as "posts" for the recent-15 table unless the recent window is
  reply-dominated (say so and show a mixed table).
- **Threads:** group by `conversationId`. Treat a thread as one unit; the
  opener's first line is the hook. On the winners section, store the opener
  full text + thread length, not every tweet.
- **Engagement** = likes + reposts + replies + bookmarks. Views are a reach
  signal, not part of the ranking total (say so once on the card).

### Staging + summarize (required for deep; recommended for quick)

1. Download the dataset to
   `clients/<slug>/x-creators/.data/<handle>.json`
   (projected/minimal fields when the API supports it; otherwise full items).
2. Run:

```bash
python3 content-agent/scripts/creator-summarize/summarize.py \
  --platform x \
  --input clients/<slug>/x-creators/.data/<handle>.json \
  --out clients/<slug>/x-creators/.data/<handle>.summary.json
```

3. Read the summary + `winners_full_text` only. Never paste the raw
   1,000-post file into chat.

### Per creator, from the pull / summary

1. **Profile** — handle, name, bio, followers (`[unverified]` if missing),
   URL. Web-search fallback for followers when needed.
2. **15 most recent** — from summary `recent_15`.
3. **Top-performing (up to 5)** — from `all_time_greatest_hits` / outliers.
   State the window plainly.
4. **Story arc** — deep only, from summary `eras`, `inflection_posts`,
   `engagement_trend`, `format_mix`.

## Card score — computed from the scraped pull

Same /10 rubric as LinkedIn creators: consistency 0–4 (outliers),
engagement 0–3 (median total ÷ followers; `[unverified]` when followers
missing), activity 0–2 (posts/week), relevance 0–1 (pillar overlap).

## Strategy read

Cadence, format mix, hook patterns (verbatim quotes), pillars, tone,
CTA/reply habits, outliers-vs-baseline. Deep cards put Story arc above
Strategy read. Then "How to copy this for <client>" mapped to context.md
pillars when available.

## Output

- Card: `clients/<slug>/x-creators/<creator-slug>.md` per
  `references/x-creator-card-template.md`. Slug = kebab handle (strip `@`);
  on collision append a short name.
- Index: `clients/<slug>/x-creators/index.md` per
  `references/x-creator-index-template.md`.
- Save via `run-log` for provenance headers.
- Re-mine: show a diff summary and ask before overwriting.
- In chat: compact summary table only. Full texts live on the cards.

## Budget

State cost at the depth STOP. One run per creator. `fetch-actor-details`
once per session. Shortlist >10 → confirm before proceeding.

## Degradation order

1. **Virio down** → local `clients/` folders; single-link/list proceed with
   generic-warning path; discover needs existing context.md.
2. **Web search down** → no discover/lookalikes; single-link and list still
   work when URLs/handles are already known.
3. **Apify down** → stop and retry later, or profile-stub cards from web
   search only with every metric `[unverified]` and no posts. Never
   fabricate a recent-15 or top-posts list.

## Select what to copy (STOP)

After cards are saved, print the selectable menu (scores, top posts, named
patterns) in chat, then ask. User picks whole creators, specific posts,
and/or specific patterns. "Nothing yet" exits cleanly with cards on disk.

## Compile the client strategy

`clients/<slug>/x-creators/strategy.md` per
`references/x-creator-strategy-template.md` — post strategy, not copying,
posting schedule, example posts, library table. Save via `run-log`. Diff +
ask before overwriting an existing strategy.md.

## Handoffs — offers, never auto-run

1. **Compile <creator> into a reusable style profile** — copy winners into
   `styles/<creator-slug>/examples/` and run copy-post `style-library`.
2. **Draft in their style for <client>** — copy-post with a winning post as
   the example, guided by strategy.md.
3. **Mine more / refresh / deepen a card** — rerun this skill.

**No scout handoff.** Scout is LinkedIn-lane specific. Say so if asked.

"None" exits cleanly.

## Rules

- Stop at every marked decision point — search angles, present-creators,
  list-mode resolution, depth choice, lookalike offer, select-what-to-copy,
  card/strategy overwrite.
- No pipeline coupling: never trigger the post orchestrator; a card feeds
  style-library / copy-post, it does not replace them.
- Purpose guard: outreach scoring, tiers, or DM drafting → out of scope
  (point at founder-gtm `gtm-x-outreach` if they want DMs).
- Platform guard: LinkedIn URLs → `creators` skill.
