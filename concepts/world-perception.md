---
type: concept
title: "Showing a world to a model"
updated: 2026-12-29
reviewed: 2026-12-29
status: contested
---

# Showing a world to a model

**Definition:** The form in which a running world reaches a language model, also called the *state representation*: sentences, structured fields, a list of changes, pictures, or calls that let it look for itself. The form decides how much the model understands, how old its view is and what each step costs.

## Why it matters

The same model on the same board can look clever or helpless. In a one-run check, Gemini 3.1 Pro lost a puzzle after 200 to 300 actions when the board came as a table of numbers. It needed 12 to 24 actions with a picture, and 12 once the board was also explained. [Measured and guessed, Nov 2026](../sources/2026-11-04-banwait-measured-and-guessed-perception.md)

Size matters as much, because the view is sent again on every step. A shipped teammate keeps its whole context near 5,000 tokens. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md)

## What to do

**Start from the engine, not from the screen**

- If you own the world, hand over what the engine already knows. The first bots of one shipped shooter read rendered frames, and one server carried fewer than 1,000 of them. With positions from the engine it carried 2,918. [ParliRobo, Oct 2023](../sources/2023-10-29-zheng-parlirobo-lightweight-bots.md)
- Cut that state down to what the character could see and hear. [ParliRobo, Oct 2023](../sources/2023-10-29-zheng-parlirobo-lightweight-bots.md)
- Plan descriptions as content work. What nobody has put into words does not exist for the model: an assistant in a Ubisoft demo could not read the graffiti. [Teammates, Nov 2025](../sources/2025-11-25-gamesbeat-ubisoft-teammates.md)
- Put current values into every prompt. A Pokémon agent kept insisting that its moves were used up. Telling it to check did not help, and showing the numbers did. [Gemini Plays Pokémon, Aug 2025](../sources/2025-08-13-zhang-making-of-gemini-plays-pokemon.md)

**Write it so that a model can use it**

- Use sentences with relative places ("two steps west"). Small and mid-sized open models often walked away from a goal given as coordinates. JSON helped one of them and cut another from 0.67 to 0.27. [State design, Jan 2026](../sources/2026-01-25-wong-state-design-matters.md)
- Compute distance, reach, containment and counts in code, and state them as facts. Print anything inferred as a guess, with the action that would test it: such guesses held in 6% to 50% of checks on new games. [Measured and guessed, Nov 2026](../sources/2026-11-04-banwait-measured-and-guessed-perception.md)
- Let the model point at labels, not positions. With a *set of marks* on the picture, three hosted models chose the right one in 76.8% to 83.9% of cases. Asked for pixel coordinates, they were right in 4.5% to 68.6%. [GPTNT, Jun 2026](../sources/2026-06-26-parekh-gptnt.md)
- Have the interface ask back when an order fits several things. Models noticed that in only 7.3% of cases. [GPTNT, Jun 2026](../sources/2026-06-26-parekh-gptnt.md)

**Keep it small and current**

- Show a large world as a *scene graph*, a tree of places that starts closed, and let the agent open and close branches. One office map shrank from 6,731 to 878 tokens. The names of places carry the search, so make them telling. [SayPlan, Jul 2023](../sources/2023-07-12-rana-sayplan.md)
- Send changes between full views, never instead of them. An agent that sees only what changed misses distant effects and decides that its action failed. Resend the full view at the start, after a context cut and on request. [Measured and guessed, Nov 2026](../sources/2026-11-04-banwait-measured-and-guessed-perception.md)
- Throw observations away after use and keep plans and promises. [PUBG Ally, Sep 2026](../sources/2026-09-24-krafton-pubg-ally.md) An object that the agent stored in a variable shows the past, so stamp it with a time or query it again. [Factorio, Mar 2025](../sources/2025-03-06-hopkins-factorio-learning-environment.md)
- Keep the list of visited and unvisited places in code. Models return to rooms that they have already searched. [BALROG, Nov 2024](../sources/2024-11-20-paglieri-balrog.md)

**Use pictures on purpose**

- Try a small, clean image where layout matters. A 64×64 board costs about 4,000 tokens as text and about 308 as an image, and GPT-5.6 Sol scored slightly higher with the image. [VISTA, Oct 2026](../sources/2026-10-01-han-vista-visual-harness.md)
- Store past frames outside the context and offer a tool that enlarges a region. [VISTA, Oct 2026](../sources/2026-10-01-han-vista-visual-harness.md)
- Describe what changed in words. For models that write robot programs this beat attaching camera images. [CaP-X, Mar 2026](../sources/2026-03-23-fu-cap-x-coding-agents.md)

**Test the eyes apart from the head**

- Replay a failed step with the state written out in full. If the answer becomes right, the fault was in the view. That is this brain's reading of a test in which one model used up its actions on screenshots alone and solved the level in 6 with an explanation added. [Measured and guessed, Nov 2026](../sources/2026-11-04-banwait-measured-and-guessed-perception.md)
- Test on content that the model cannot have read about. Playing a famous game "from pixels", Fable 5 named an item 141 turns before the game handed it over. [Vision-only Pokémon, Jul 2026](../sources/2026-07-25-hu-vision-only-pokemon-replication.md)

## Where sources disagree

**Does a picture help?**

- **It often hurt.** Among models of 2024, adding an image to a description lowered the score of four in seven. [BALROG, Nov 2024](../sources/2024-11-20-paglieri-balrog.md) Small open models gained little or lost. [State design, Jan 2026](../sources/2026-01-25-wong-state-design-matters.md)
- **It helps a frontier model that has time.** In a paused shooter Gemini 3.1 Pro scored 0.27 on text, 0.69 on the image and 0.86 on both. With the world running every 250 ms, both together scored 0.18. [ROAR, Oct 2026](../sources/2026-10-16-wang-roar.md)

**Must state come from the engine?** In 2025 one builder judged text from game memory necessary. [Gemini Plays Pokémon, Aug 2025](../sources/2025-08-13-zhang-making-of-gemini-plays-pokemon.md) A year later Fable 5 won a first badge from screenshots alone, for $65.40. [Vision-only Pokémon, Jul 2026](../sources/2026-07-25-hu-vision-only-pokemon-replication.md)

This brain's reading, which is a synthesis: eyes have improved faster than speed. In a live world begin with engine state in words, add one small image where layout decides, and pay for looking only on the slower calls.

## Related

[Worlds open to agents](worlds-open-to-agents.md) · [Agents in real time](real-time-agents.md) · [Embodied control](embodied-control.md) · [Bot movement and sensing](bot-movement-and-sensing.md) · [Context engineering](context-engineering.md)
