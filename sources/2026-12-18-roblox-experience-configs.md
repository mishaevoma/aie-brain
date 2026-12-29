---
type: source
title: "Experience configs"
author: "Roblox"
publisher: "Roblox Creator Hub documentation"
url: https://create.roblox.com/docs/production/configs
published: 2026-12-18
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-parameters]
---

# Experience configs

**In one line:** a mature game platform's way to change live values: typed keys, a draft that must be published, history with restore, and running code that decides when to pick up the new value.

## What it says

- [shipped] A config is a key with a string, number, boolean or JSON value, read by server scripts. A game can have 1,000 active configs.
- An edit is first staged, visible only to the team in Studio. "Publish now" reaches players in roughly 15 seconds to 1 minute. The alternative spreads the change over 15 minutes.
- History records who changed what and when, with old and new values. Restoring stages the old value, discards other staged changes, and still has to be published.
- Values can differ by country, tenure, spending and similar traits, with up to 100 conditions per game and 20 per key. The first matching rule wins.
- A running script holds a snapshot that does not change by itself. An event announces an update and the script chooses when to refresh. For a competitive shooter the docs suggest between rounds.
- A test value can be set on one live server and lasts for that server's lifetime.
- If the connection drops, the last values stay.
- In the [web API](https://create.roblox.com/docs/cloud/guides/configs) a draft returns a hash that publishing requires, so a stale draft is refused. The full overwrite call removes every key left out.
- [Experiments](https://create.roblox.com/docs/production/experiments) run 14 to 60 days and lock the key meanwhile. In the first 24 hours three metrics refresh every 5 minutes, and harm is flagged when the whole confidence interval lies below a threshold (playtime -10%, revenue per user -20%, payer conversion -20%), and only with at least 10,000 players enrolled. The owner is notified and decides. Games under 1,000 daily players may learn little.

## What to do with it

- Copy the shape: the agent writes a draft with a reason, and a separate step publishes it.
- Put your own service in front of the API. Drafting and publishing share one write permission, and the docs show types but no minimum, maximum or validator.
- Send the hash of the draft you read, so an agent cannot overwrite a person's edit.
- Keep the full overwrite call away from the agent.
- Try a value on one server, publish gradually, and apply it between rounds.
- Below 10,000 players in a test, do not rely on the platform to notice harm.

## Terms

- **early harm** — a first-day check that looks only for damage.

## Caveats

- The 15-minute rollout is only described as gradual. No health check or automatic rollback is mentioned.
- The API guide gives a limit of 100 keys, against 1,000 on the main page. I could not settle which applies.
- The missing ranges and split permissions are my reading, not a statement by Roblox.
- Vendors differ on what an agent may do. [Firebase's MCP server](https://firebase.google.com/docs/ai-assistance/mcp-server) has a tool that publishes or rolls back a whole template, with the user's approval. [Metaplay's](https://www.metaplay.io/blog/portal-mcp-give-your-ai-tools-access-to-your-game-infrastructure) (March 2026) cannot change game configs, player data or server settings.
- Dated by the `last_updated` field shown on all three pages.
