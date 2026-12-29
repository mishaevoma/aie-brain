---
type: source
title: "Grey Goo Fence"
author: "Andrew Linden and Second Life residents"
publisher: "Second Life forums archive, Linden Lab"
url: https://forums-archive.secondlife.com/54/90/105838/1.html
published: 2006-05-10
ingested: 2026-12-29
kind: article
read: full
concepts: [live-world-scripting]
---

# Grey Goo Fence

**In one line:** the first defence against self-copying scripts in a live world was a creation-rate limit counted for the whole family of an object, because limits on a single object do nothing when every copy brings its own allowance.

## What it says

- [shipped, postmortem] A Linden Lab developer announces a throttle on three script calls: creating an object, and giving one item or a list of items.
- The first setting was 240 events in 6 seconds, then failure until 12 quiet seconds had passed. The number came from a scan of normal creation rates, not from theory.
- Counts are kept per region under two keys: the item combined with its owner, and a family number that every created object inherits. When the family passes the limit, all of it is blocked.
- A blocked object also loses its movement energy, and temporary objects are deleted. The script itself keeps running. Error messages are limited to 8 every 2 seconds.
- The stated aim was modest: contain explosive growth and leave slow growth for people to stop by hand. The developer admits holes and doubts that so permissive a world can ever be fully safe.
- Honest content was hit: house and castle builders, fractal shapes, artificial life, vendors. One known construction tool could not be told apart from an attack until it stopped growing.
- Residents measured lower limits than announced. The developer then confirmed unadvertised extra points for physical objects and for recursive creation.
- Worn objects were exempted from the creation limit on 31 May 2006. In September a penalty based on object names was withdrawn as a bad idea, in favour of recursion as the main signal and a higher overall rate.
- Delaying calls instead of failing them was considered. The worry was that a delayed swarm wakes later in bursts.

## What to do with it

- Give every spawned object and script the identity of the root that caused it, and charge the root's budget.
- Count depth and age as well as rate: young objects deep in a chain are the warning sign.
- Set the first limit from logs of real use, publish it, and return an error that a script can handle.
- Fail fast for the whole family, and keep a way to list and delete a family.
- Prefer a better signal to a longer list of exemptions.

## Terms

- **grey goo** — scripted objects that copy themselves until a region or the grid fails.
- **family** — an object together with everything created from it, tracked by an inherited id.

## Caveats

- A forum thread of four pages from 10 May to 26 September 2006. All pages were read. Later rules are not covered.
- The fence did not end the attacks. Linden's blog reports all scripts on the grid switched off on [18 September 2006](https://lindenlab.wordpress.com/2006/09/18/second-life-grid-issues-resolved-2/) and another attack on [19 November 2006](https://lindenlab.wordpress.com/2006/11/19/grey-goo-on-grid/).
- What a script may do to a person is asked for separately: see [llRequestPermissions](2025-11-20-linden-llrequestpermissions.md).
- An emergency update in October 2006 [misjudged legitimate content](https://lindenlab.wordpress.com/2006/10/09/goo-fence-error-message/).
