# Virio marketplace handoff

This repo is a snapshot of [jslizar/marketplace](https://github.com/jslizar/marketplace) as of the handoff date, prepared so Virio coworkers keep working after Jacob Lizarraga leaves.

**Coworkers:** stop installing from `jslizar/marketplace`. Point Claude at **this** marketplace instead (Virio org URL once transferred).

## What this marketplace ships

| Plugin | Version (at handoff) | Virio dependency |
|---|---|---|
| `content-engine` | 0.12.0 | **Hard.** Client resolution via Virio MCP (`content_publishers_list`, `content_settings_get`, `read_linkedin_uri`). Format libraries under `library/virio`, `library/millies`, `library/emerging`. |
| `content-interview` | 1.2.0 | **Hard.** Virio FOC resolution + hardcoded Virio Notion collection IDs (below). |
| `watt` | 1.0.0 | Client toolkit for Watt / Jared Parker. Separate Watt package also shipped in the handoff archive. |
| `copy-post` | 0.4.0 | Soft. Prefers `clients/<slug>/context.md`; mentions Virio/Lineage tone import. |
| `gtm-strategy-suite` | 0.1.0 | None |
| `dm-master` | 1.0.0 | None |
| `lets-get-curious` | 1.0.0 | None |
| `linkedin-strategy` | 1.0.0 | None (research provenance only) |
| `wartime-advisor` | 1.0.0 | None |
| `systems-thinking` | 1.0.0 | None (third-party CC BY-SA 4.0) |

## Install for coworkers

1. In Claude (Cowork or CLI): add this marketplace URL once Virio owns it.
2. CLI example: `/plugin marketplace add <virio-org>/marketplace` then `/plugin install content-engine@<marketplace-name>`.
3. Connect the **Virio MCP** connector in Claude settings. Without it, `content-engine` and `content-interview` degrade to local `clients/` folders only.
4. Optional: HubSpot / Attio connectors for CRM enrichment.

## Virio Notion IDs baked into `content-interview`

These live in `plugins/content-interview/skills/interview-kit/SKILL.md`:

| DB | Collection ID |
|---|---|
| Accounts | `collection://dd9f23d5-af4c-40ff-b5ab-ebedb4a64ffd` |
| Strategy | `collection://38350369-c22f-815a-ba22-000bc1c510ae` |
| Meetings | `collection://634a0a1f-f9fd-4ef1-b0d9-7dd6c04c07d1` |

If Virio moves these databases, update that skill file and bump the plugin version.

## Library refresh (was on Jacob's machine)

`content-engine` format libraries were refreshed by a personal cron:

- Scripts lived under Jacob's `content-agent/scripts/{library-refresh,viral-scan}/`
- Wrote into `library/virio/<lane>/` and `library/emerging/`
- Hit Jacob's personal Supabase project `jacob-content` (`bqvsughoqemcbjemytma`) for viral post tables
- Published back into this marketplace via rsync + git push

**Virio options:**

1. **Freeze the library** at this snapshot. Formats keep working; they just stop auto-updating.
2. **Rebuild refresh** against a Virio-owned Supabase (or other store) and a Virio-owned machine/CI. Point cron at this repo instead of `jslizar/marketplace`.

Do not expect Jacob's personal Supabase or machine to keep serving Virio after departure.

## Publish workflow (for whoever maintains this)

1. Edit a plugin under `plugins/<name>/`.
2. Bump `version` in `.claude-plugin/plugin.json` for behavior changes.
3. Mirror the version in `.claude-plugin/marketplace.json`.
4. Commit and push `main`. Coworkers pick up updates via Claude's plugin update flow.

Library-content-only changes in content-engine may bump `library/VERSION` instead of the plugin version (see plugin README).

## Ownership transfer

1. Create or pick a Virio GitHub org/account.
2. Transfer this repo (or push this tree) to that org.
3. Announce the new marketplace URL to the team.
4. Jacob will strip Virio-specific plugins from his personal `jslizar/marketplace` after transfer is confirmed.

## Watt

Watt is included in this marketplace (`plugins/watt/`). A fuller Watt handoff package (plugin + client context + Notion-synced content) ships separately in the handoff archive as `watt-package/`. Give that zip to whoever inherits the Watt account.

## Contact

Questions about how these plugins were built: Jacob Lizarraga (`jslizar` on GitHub). Day-to-day Virio product access: use Virio MCP + Notion teamspaces, not Jacob's personal accounts.
