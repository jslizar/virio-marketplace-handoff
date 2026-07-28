---
client: <slug>
type: x-creator-card
date: <YYYY-MM-DD>
status: raw
title: "<Creator Name> — X creator strategy card"
run_id: <YYYY-MM-DD-<client>-x-creators-NN>
command: </content-engine:x-creators | null>
skills: [<from run-log resolver>]
plugins: [<from run-log resolver>]
connectors: [<from run-log resolver — apify|exa|virio (context only), whichever actually answered>]
sources: [<queries run + URLs actually read>]
creator: <Creator Name>
creator_slug: <kebab-full-name-or-handle>
x_url: <https://x.com/...>
handle: <@handle>
followers: <n | "[unverified]">
mode: <discover | single-link | list>
depth: <quick | deep>
score: <n>/10
---

# <Creator Name> — X creator strategy card

Up: [X creator roster](index.md)

> 🕵️ X strategy card for <client>: <one line — who this is, why they made the cut, depth, which sources answered, mined <YYYY-MM-DD>>.

## Profile

<Name, @handle, bio, followers, verified flags, profile URL — each with its
source (apify author metadata | web). `[unverified]` where no source answered.
Never estimated. Note: apidojo/twitter-profile-scraper often omits
`author.followers` — mark `[unverified]` and web-search if needed.>

## Metrics snapshot

<Posts in pull · original posts vs replies vs quote-tweets vs pure retweets
(pure RTs excluded from strategy stats) · median total engagement
(likes + reposts + replies + bookmarks) · outliers (≥ 2× median) ·
engagement-rate proxy (`[unverified]` if followers are) · views as reach
signal when present · score breakdown: consistency n/4 + engagement n/3 +
activity n/2 + relevance n/1. Every number traces to a post listed below.>

## 15 most recent posts

<Table, newest first, originals + QTs preferred; note if the recent window
is reply-heavy. Fewer than 15 available → state the actual count and why.>

| # | Date | Hook (first line, verbatim) | Format | Likes | Reposts | Replies | Views | URL | Source |
|---|---|---|---|---|---|---|---|---|---|

## Top viral posts

<Up to 5, best first — top of the scraped pull by total engagement
(likes + reposts + replies + bookmarks), window stated plainly ("top of
their last 100 posts" / "top of 12-month deep pull"). Per post: verbatim
hook as a blockquote · metrics · posted date · URL · outlier flag when
≥ 2× median · thread flag when conversationId groups a thread · one line
on why it hit. If engagement is uniform, say so. Never padded.>

## Winning posts — full text

<Full post text verbatim for up to 5 winners, each under its own `### <hook>`
heading with the post URL. For threads: opener + note on thread length;
do not dump every reply tweet. Feeds post-deconstruct / style-library
without re-scraping.>

## Story arc

<Deep pulls only — omit this section on quick cards. Derived from the
staged `.data/` summary, not from eyeballing raw JSON:

- **Eras** — what they posted about per quarter (or month if <6 months of
  data) and how the mix shifted
- **Inflection posts** — outliers that mark a topic or format turn
- **Engagement trend** — median engagement over time (up / flat / down),
  with the window
- **Formats tried / kept / dropped** — single / thread / QT / media mix
  over eras
- **All-time greatest hits** — top posts across the full deep pull, not
  only the recent window

Follower growth over time is NOT in the scrape — do not invent a trajectory
from audience size.>

## Strategy read

<Derived only from the rows above — no vibes:
- **Cadence** — posts/week from the pull dates (originals only)
- **Format mix** — single / thread / QT / media / reply split
- **Hook patterns** — quote 2–3 verbatim opening lines and name the pattern
- **Pillars** — the 3–5 topics they actually post about
- **Tone** — analyst / practitioner / provocateur / educator / operator
- **CTA / reply habits** — what they ask for, how often they reply vs broadcast
- **Outliers vs baseline** — what separates their viral posts from their median post>

## How to copy this for <client>

<3–5 bullets: which patterns transfer to <client>'s voice and pillars, what
NOT to copy (off-ICP, off-voice, breaks a Canon hard constraint), and which
client pillar each transferable pattern maps to. If context.md was missing,
this section is generic and says so.>

## Provenance & caveats

<Queries run, actor + input shape, depth, sources that were down or returned
thin, every `[unverified]` field listed, shelf life (engagement data decays —
re-mine after ~4 weeks).>
