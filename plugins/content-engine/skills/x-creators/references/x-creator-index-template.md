---
client: <slug>
type: x-creator-index
date: <YYYY-MM-DD of last update>
status: raw
title: "<Client> — X creator roster"
run_id: <run that last touched this>
command: </content-engine:x-creators | null>
skills: [<from run-log resolver>]
plugins: [<from run-log resolver>]
connectors: [<from run-log resolver>]
---

# <Client> — X creator roster

Up: [<Client>](../context.md)

> 🗺️ X creators mined for <client> — <N> carded, <N> dropped. Each row links to its strategy card. Updated <YYYY-MM-DD>.

## Roster

<Sorted by score, best first. "Last mined" tells you when a card goes stale.>

| Creator | Handle | Score | Depth | Outliers | Cadence | Last mined | Card |
|---|---|---|---|---|---|---|---|

## Dropped

<Every creator that discovery surfaced but the hard filters removed, with the
reason — so the next run doesn't resurface them and the filters stay auditable.>

| Creator | Handle | Reason |
|---|---|---|
| <name> | @handle | competitor — <company> is in <client>'s competitive set |
| <name> | @handle | inactive — <n> original posts in last 90d |
| <name> | @handle | duplicate of <name> |
| <name> | @handle | no verifiable profile URL |

## Strategy

<Link to [strategy.md](strategy.md) once compiled, with its date. "Not
compiled yet" until then.>

## Handoffs done

<Which creators got compiled into style profiles, with links — so the same
handoff isn't rebuilt twice. No scout handoff on X (scout is LinkedIn-lane).>

- <Creator> → style profile: [styles/<creator-slug>/profile.md](../../../styles/<creator-slug>/profile.md) (<YYYY-MM-DD>)
