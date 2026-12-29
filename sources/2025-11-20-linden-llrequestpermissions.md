---
type: source
title: "llRequestPermissions"
author: "Linden Lab documentation team, adapted from the Second Life Wiki"
publisher: "Second Life Creation (create.secondlife.com), Linden Research"
url: https://create.secondlife.com/script/lsl-reference/functions/llrequestpermissions/
published: 2025-11-20
ingested: 2026-12-29
kind: docs
read: full
concepts: [live-world-scripting]
---

# llRequestPermissions

**In one line:** a script that wants to act on someone's avatar must ask that person for named powers, one person at a time, and loses any power it leaves out of its next request.

## What it says

- [shipped] The call names an avatar and a set of powers, such as animating it. The person sees a dialog, the script keeps running, and the answer arrives later as a `run_time_permissions` event.
- Many powers can be asked only of the object's owner. Objects a person wears get some powers without a dialog.
- Grants do not add up. A power that is missing from the next request is released.
- A grant belongs to one script, not to its object, and a script holds grants from one avatar at a time.
- Asking is limited too: the viewer allows five permission dialogs in ten seconds from any one agent to another. Dialogs never expire.
- After a non-automatic grant the person gets a chat notice with the object, its owner, its location and the powers given.
- A "Stop Animating Me" menu item takes the two animation powers back, if the script is in the same region and not worn by that person.
- A sibling page shows a second model. `llRequestExperiencePermissions` bundles six powers (controls, animation, attach, track camera, control camera, teleport) in one lasting, grid-wide decision for every script in the named experience.
- Others bound the powers. Teleport works only on the owner, unless an experience was accepted, and at most 10 times in 15 seconds. Push works only where the land allows it or the land owner owns the script, and it drains the object's energy.

## What to do with it

- Give agent-written scripts no standing power over people. Let them ask for named powers when needed, and treat refusal as a normal result.
- Make each request replace the last one, so that powers cannot pile up.
- Limit how often one party may ask another, not only how often a script may act.
- Tell the person who acted, with what object, and where, and give them a one-step release.
- Use a lasting bundled consent only for a curated set of scripts, because scripts added later inherit the approval.
- Review exemptions. Here a script that has taken controls keeps running on land that bans outside scripts, so that vehicles work.

## Terms

- **run_time_permissions** — the event that tells a script what was granted.
- **experience** — a named group of scripts that shares one lasting permission decision per person.
- **energy** — a per-object budget that scales physical effects such as a push.

## Caveats

- The date is the page's first commit in the public documentation repository. The text comes from the older Second Life Wiki, so the rules are older.
- Experience, [teleport](https://create.secondlife.com/script/lsl-reference/functions/llteleportagent/), [push](https://create.secondlife.com/script/lsl-reference/functions/llpushobject/) and [controls](https://create.secondlife.com/script/lsl-reference/functions/lltakecontrols/) facts come from sibling pages of the same reference, not from this page.
- The page does not say which powers are owner-only, or what abuse led to each rule. The older wiki, which may, refused automated reading.
- How much a script may create is a separate limit: see [Grey Goo Fence](2006-05-10-linden-grey-goo-fence.md).
- Reference text only: no evidence on whether people read the dialogs.
