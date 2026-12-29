---
type: concept
title: "Bots as opponents and companions"
updated: 2026-12-29
reviewed: 2026-12-29
status: evolving
---

# Bots as opponents and companions

**Definition:** Bots that people play against or beside. They need enough skill to matter, limits that make them fair, and behaviour that a person can read. How to measure this is on [evaluating bots](bot-evaluation.md).

## Why it matters

Skill at winning and quality as company are different things. In a test by Electronic Arts researchers the bots with the best aim won the fewest games. A team led by Gemma 3 did not win significantly more or less than a hand-written one, yet nine of 15 players found it the most human. [Planner and skills, Jun 2026](../sources/2026-06-18-hosch-llm-planner-rl-skills.md)

Unfair matches drive people away. When Activision loosened skill matching in Call of Duty for a month, 90% of players came back less often. [Skill in matchmaking, Jul 2024](../sources/2024-07-25-activision-role-of-skill-in-matchmaking.md)

## What to do

**Decide what the bot is for**

- Choose between an opponent that plays to win and *fun AI*, which gives an interesting fight and is meant to be beaten. The choice sets its goals, its forbidden tactics and how you judge it. [Playing to lose, Aug 2010](../sources/2010-08-30-johnson-playing-to-lose.md)
- Let people win, or let them see why they lost. Luck on the machine's side reads as cheating. [Playing to lose, Aug 2010](../sources/2010-08-30-johnson-playing-to-lose.md)

**Give it human limits**

- Put the limits into the senses and the hands: a field of view, imprecise hearing, a reaction time, a delay before firing, a view that turns like a spring. Keep them as data, and skill levels and personalities come out of the same few numbers. [Counter-Strike bot, Mar 2004](../sources/2004-03-22-booth-counter-strike-bot.md)
- Build one strong bot and derive the weaker ones by later decisions and missed actions. [Shūkai, Jun 2024](../sources/2024-06-03-zhang-shukai-fighting-game-agents.md)
- Work on movement first. Judges picked the person over a walking bot with an accuracy of 0.83. After smoother turns and fewer wall hits it was 0.50, which is chance. [Navigates like me, Mar 2023](../sources/2023-03-02-milani-navigates-like-me.md)
- Break the patterns that give a bot away: knowing the goal from the first second, fleeing at a fixed health, standing still, one tactic every round. [Planner and skills, Jun 2026](../sources/2026-06-18-hosch-llm-planner-rl-skills.md)
- Look at what you already record. Street Fighter 6 cuts online matches into short clips of input and replays the one that fits the situation best, slips included. Over 50,000 combinations of character, controls and rank are refreshed about once a week. [V-Rival, Aug 2025](../sources/2025-08-05-capcom-sf6-v-rival.md)

**Make a companion that people trust**

- Make holding back the default. Ellie in The Last of Us may shoot only while the player fires, brawls or is in danger, and loses that permission when the player hides again. [Ellie, Apr 2015](../sources/2015-04-17-dyckhoff-ellie-buddy-ai.md)
- Turn a failure that ruins the player's plan into a rule. Ellie's hiding worked 90 to 95% of the time, which was not enough, so enemies ignore her while the player sneaks. [Ellie, Apr 2015](../sources/2015-04-17-dyckhoff-ellie-buddy-ai.md)
- Let it speak only of what the player can check from where they stand. [Ellie, Apr 2015](../sources/2015-04-17-dyckhoff-ellie-buddy-ai.md) Pair every "look there" with a marker. [Elizabeth, Mar 2014](../sources/2014-03-20-gamesbeat-elizabeth-companion.md)
- Choose its place by the player's attention: near and in view while exploring, out of the line of fire in a fight. [Elizabeth, Mar 2014](../sources/2014-03-20-gamesbeat-elizabeth-companion.md)
- Ration help with long timers. A gift every minute stops being one. [Ellie, Apr 2015](../sources/2015-04-17-dyckhoff-ellie-buddy-ai.md)

Both companions belong to games with one player. This brain's reading is that their hidden tricks do not carry over to a shared world, where somebody else is always watching.

**Match fairly and say so**

- Match by skill for everyone. Shielding only the weakest quarter still made more people quit. [Skill in matchmaking, Jul 2024](../sources/2024-07-25-activision-role-of-skill-in-matchmaking.md)
- Use *bot fill* where the bots can keep up. Respawn found a few bots good for low-skill lobbies at quiet hours and harmful above. It keeps them out of ranked play and out of the player's own squad. [Apex tests, Jun 2026](../sources/2026-06-08-respawn-apex-matchmaking-tests.md)
- Give bots an account type of their own, and decide what they may enter. [Lichess, May 2018](../sources/2018-05-08-lichess-welcome-bots.md)
- Treat "player" and "fair match" on your product page as claims about who is on the other side. In a United States case about cash tournaments, unannounced bots had filled seats, and some were scored to fix the result. [Papaya ruling, Oct 2025](../sources/2025-10-27-sdny-skillz-v-papaya-bots.md)

## Where sources disagree

**Must people be told?**

- **It works without.** Shūkai's agent played over 500 million matches in Naruto Mobile, return visits rose by 4% on average, and its makers tried to keep players from noticing. [Shūkai, Jun 2024](../sources/2024-06-03-zhang-shukai-fighting-game-agents.md)
- **Hiding has a price.** In the cash-game case, customers had been told over 200 times that there were no bots. After a jury verdict the judge ordered the company to pay $719 million. It has appealed. [Papaya ruling, Oct 2025](../sources/2025-10-27-sdny-skillz-v-papaya-bots.md)
- **Telling costs little in solo play.** Players who knew that a game adapts to them were more immersed. They had reservations about the same help among rivals. [Told or not told, Dec 2018](../sources/2018-12-05-denisova-deceptive-expectations-adaptation.md)
- **The law may ask for it.** In the EU an AI system that answers people by text, voice or action must be recognisable as one by first contact. For games the exemption covers only single-player ones where it is obvious. The text does not name opponents in a match, so take advice on silent bots. [EU guidelines, Nov 2026](../sources/2026-11-12-commission-article-50-guidelines.md)

**May a companion cheat its way back to the player?** Ellie is never teleported to keep up. [Ellie, Apr 2015](../sources/2015-04-17-dyckhoff-ellie-buddy-ai.md) Elizabeth is, out of sight. [Elizabeth, Mar 2014](../sources/2014-03-20-gamesbeat-elizabeth-companion.md)

This brain's reading, which is a synthesis: people object to three different things, namely not being told, having no choice, and being steered towards a result. An announcement settles only the first.

## Related

[Characters that talk to strangers](public-character-safety.md) · [Classical game AI](classical-game-ai.md) · [Learned game agents](learned-game-agents.md) · [Evaluating bots, and bots as testers](bot-evaluation.md) · [Directors and game masters](ai-directors.md) · [Characters that remember](persistent-characters.md) · [Worlds open to agents](worlds-open-to-agents.md)
