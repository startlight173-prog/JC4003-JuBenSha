---
name: jubensha-generation-skill
description: Generate a complete staged Jubensha tabletop game with private roles, player-accessible evidence and a DM who can adjudicate multiple endings.
---

# Generate a Jubensha game

Use this entry point, the supplied text of the eight distinct resources linked below, and the user's labelled input in one text conversation. Resource paths identify supplied text. All game content can be generated directly in the response. Apply the input contract to the user's input block only. If a required resource is absent, identify its exact relative path and ask for its text before generating the game.

Treat intermediate tables as working material for this run. Reuse the same event (E1…), player (P1…), round (R1…) and clue (C1…) identifiers wherever they refer to the same item. The host rules are supplied once and used at two different stages.

| Step | Apply | Pass forward |
|---|---|---|
| 1 | [Input contract](references/input-contract.md) | Validate the user's lines and resolve the optional default. Proceed when the input is valid. |
| 2 | [Story design](references/story-design.md) | Fix one truth, the event timeline, player roster and public opening. Derive a fresh incident and mechanism from this input. |
| 3 | [Character generation](references/character.md) | Produce one private booklet per player and a DM-only knowledge and objective table. |
| 4 | [Host guide · plan rounds](references/host-guide.md) | Set round IDs, decisions, release windows and the final decision point. |
| 5 | [Evidence design](references/evidence.md) | Allocate clue cards to those rounds and recipients. Provide playable card text, the DM key and paths to each essential inference. |
| 6 | [Host guide · finish the guide](references/host-guide.md) | Bind the actual clue IDs to their releases. Complete the host script, endings and individual adjudication. |
| 7 | [Final solution](references/solution.md) | Connect obtainable evidence to the fixed truth and explain all major clues. |
| 8 | [Play materials layout](assets/play-materials.md), then [consistency review](references/consistency-check.md) | Assemble the five sections, repair any failures at their source and recheck the affected sections. |

Return exactly these five level-two headings, in order: `Game Overview`, `Host Guide`, `Character Booklets`, `Clues and Evidence`, `Final Solution`. Use subheadings inside them for recipients and release conditions. The DM receives the master copy. Every booklet and every player-facing card must be complete enough to distribute on its own. If a check fails, repair the originating facts or release instructions, update the affected sections, and check them again before delivery.
