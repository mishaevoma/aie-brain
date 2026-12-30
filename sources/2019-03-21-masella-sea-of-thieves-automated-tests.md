---
type: source
title: "Automated Testing of Gameplay Features in 'Sea of Thieves'"
author: "Robert Masella"
publisher: "Rare, Microsoft Studios; Game Developers Conference 2019"
url: https://media.gdcvault.com/gdc2019/presentations/Masella_Robert_AutomatedTestingOf.pdf
published: 2019-03-21
ingested: 2026-12-29
kind: article
read: full
concepts: [bot-evaluation, verification]
---

# Automated Testing of Gameplay Features in 'Sea of Thieves'

**In one line:** Test character behaviour mostly with small in-engine tests that spawn one actor, set the world and tick it by hand, and keep whole-scene tests for the one successful path.

## What it says

- **Why.** An engineer's change to perception code made skeletons forget a player who stepped behind a corner. Neither the engineer nor the manual testers noticed. Beta players described duller enemies on the forum, and the fix came weeks later. [postmortem]
- **Suite, one year after release** [shipped]: 23,212 tests plus 81,700 asset checks. Actor tests are 70.2%, unit tests 22.8%, integration tests 5.4%, and screenshot, performance and bootflow tests the rest.
- **The middle layer.** An actor test treats engine objects as ordinary dependencies. Example: spawn a shadow skeleton in its dark state, set the time to midday, tick once, expect the light state. Failure and edge cases live here. A map-based integration test covers only the successful path, about one for every 12 actor tests.
- **Cost of the top layer.** A unit test took up to 0.1 seconds and an integration test about 20. The pre-submit run was meant to stay under an hour; as it grew, developers queued half a day or more.
- **Speeding up.** Related checks share one map, and the expensive player object survives between test maps.
- **Waiting.** Fixed delays broke whenever timing changed. Tests now poll each frame for the expected state and fail on a timeout.
- **Flaky tests.** The build system retries a failure once and turns red only on the second. A weekly list ranks the worst offenders. A test that keeps failing is quarantined, then deleted if nobody repairs it.
- **Results against earlier Rare games:** build verification fell from 10 days to 1.5, full-time testers from 50 to 17, and the peak bug count was 214 against nearly 3,000. Coverage reached 60% of decisions and 70% of functions.

## What to do with it

- Give every bot behaviour a test that needs no loaded level: one actor, one stimulus, explicit ticks, one assertion.
- Assert the outcome a player would see, not the frame or function that produced it.
- Budget the pre-submit run and treat its growth as a defect.
- Decide in advance how a flaky test is retried, quarantined and deleted.
- Keep people for exploration, sound, visuals and feel. The team also kept prototypes in a branch without tests.

## Terms

- **actor test** — a unit-style test that uses real engine objects in a minimal world.
- **golden path** — the successful run of a feature, without edge cases.
- **asset audit** — a check that content files are set up in a way the game supports.

## Caveats

- The comparison is with different games, a different team size and new working rules, such as fixing bugs before adding features, so tests alone did not cause the gains. Less overtime is reported as an impression, without data.
- The speaker names slower feature work, training and infrastructure as costs but gives no figure for them.
- The characters are deterministic state machines. Nothing here covers behaviour that varies between runs.
- Read from the published slides with speaker notes. The recording was not watched. The date is inferred: the notes say the game came out "a year ago yesterday", and it launched on 20 March 2018.
