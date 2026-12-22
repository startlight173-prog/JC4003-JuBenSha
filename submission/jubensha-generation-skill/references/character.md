# Character generation

## Inputs and invariants

**Receive** the validated player count, setting and tone, followed by the released story canon: `CORE-FACTS` (`F1...`), `THEME-MAP` (`T1...`), `PLAYER-ROSTER` (`P1...`), `EVENT-LEDGER` (`E0` for relevant prehistory and `E1...` for current events), `INFERENCE-TARGETS` (`I1...`) and `PUBLIC-OVERVIEW`. Keep the assigned player IDs, names, public identities, event references and facts unchanged.

Generate exactly the requested number of players, either 4, 5 or 6. The DM is separate and does not count as a player. Treat each input as a new cast: do not remove a fixed character to produce a smaller game or add a filler character to produce a larger one.

Every role must have all five of these contributions:

1. A distinct relationship or stake tied to a named event or player.
2. Useful private information that other players cannot obtain from the public opening.
3. A secret, mistaken belief, deliberate lie or concealment that creates a reason to talk or negotiate.
4. A personal objective with an observable success condition.
5. A consequential choice that can affect another player, the evidence flow or the ending.

Information must be distributed across the cast. Different players should hold different observations, relationships and goals, and no opening booklet may reveal the complete explanation.

## Knowledge boundaries

Use only information that the character could have obtained before the opening according to the `EVENT-LEDGER` time and access columns. For every fact assigned to a player, preserve the released "Knowable by P IDs and route" source rather than inventing a second source. For every role, separate:

- what they directly witnessed and the event ID;
- what another named person told them and why they trust or doubt it;
- what they infer or believe, without presenting belief as fact;
- what they deliberately lie about or choose to conceal;
- what they do not know or cannot reasonably know.

For every intentional lie or mistaken belief, record the actual fact and its source in the DM-only table. Do not leave the DM to guess whether a statement is true, false, incomplete or sincerely believed. Do not give a player later clues or another character's secret unless an earlier event establishes prior access.

## Player-count adaptation

Allocate information and interaction requirements around the requested count:

- **4 players:** Combine closely related responsibilities where needed, but preserve the essential information paths, multiple plausible perspectives and a meaningful decision for every role. Do not make one character omniscient to compensate for the smaller cast.
- **5 players:** Distribute observations, secrets, objectives and decisions across all five roles with no redundant player.
- **6 players:** Split information, relationships or decision responsibilities across the larger cast. The additional role must contribute a distinct observation, relationship, goal or consequential action; do not duplicate an existing role or add a witness with no effect.

Changing the player count must change who knows what, who must approach whom and who can affect the outcome. Merely renaming, deleting or duplicating a role does not satisfy the input.

## Role design

For each player:

1. Connect the background and relationships to specific events and named players. Give the role a personal stake in the central incident or its consequences.
2. Provide at least one piece of private information that is useful for testing an `I` inference or challenging another account. Keep the information compatible with the claimed fact `F`, canonical event `E0` or `E1...` and witness observation released by story design.
3. Give the role a secret, conflict, unreliable account or difficult choice that can motivate cooperation, concealment, accusation or defence. Several characters should have a plausible reason to be suspected or questioned, but only the fixed core truth may govern what actually happened.
4. Give the role an achievable personal objective and state the exact action, disclosure, protection, recovery or decision the DM can observe to judge success. Also identify at least one way the objective can fail or conflict with another player's objective.
5. Name the first player the character should approach, what they want to ask or exchange, and what they may choose to reveal or withhold.
6. Give the role at least one decision that could affect the evidence flow, another player's objective, an alliance or the eventual ending. Leave exact clue IDs and release schedules to the later host and evidence stages.

Distribute the released observation channels across characters without forcing any player to reveal their information. A player may hold an opening observation, be able to verify or challenge it, or possess the relevant stake that causes another player to approach them. Do not put the complete inference, the core-fact answer or the same observation channel in every booklet.

## Theme participation

Use the `THEME-MAP` to make structural themes playable rather than merely visible. Every theme marked `Structural? Yes` must have at least one named player who can notice, know, claim or care about its released "Player-visible trace." Do not copy the hidden explanation into the player booklet.

| Theme ID | Player-visible trace from story canon | Player(s) with access | What that player knows, believes or suspects | Why the player cares | How it may be revealed, tested or concealed |
|---|---|---|---|---|---|

The table may assign one theme trace to several players with different perspectives, but each structural theme must have a concrete route into conversation, choice or evidence use. A role may not mention a theme only as decorative vocabulary.

## Character Booklet template

Generate one separately distributable private booklet for every player:

```text
### P[number] - [Name]

**Public identity:** ...
**Background:** ...
**Relationships:** ...
**What you know at the opening:** [fact] - [F/E ID, person or source]
**Private information:** ...
**Secret or information to conceal:** ...
**What you believe, doubt or do not know:** ...
**Personal objective:** ...
**How the DM will know you succeeded:** [observable condition]
**First interaction:** Speak to [named player] about [specific matter].
**Opening question or request:** ...
**Decision that may matter:** ...
```

Address the recipient directly as "you." Include only that player's distributable information. Do not include the DM's truth assessment, another player's private booklet, solution-only facts or later clue cards.

## DM-only character key

After the booklets, build one separate DM-only table. This table is not distributed to players.

| Player | Relationships and stake | Relevant inference IDs (`I...`) | Known fact and source (`F/E`, person or route) | Unknown or inaccessible facts | Secret, false belief or deliberate lie and actual fact | Objective and observable success test | Named interaction and question | Consequential decision |
|---|---|---|---|---|---|---|---|---|

For each row, reconcile the known facts against `CORE-FACTS` and `EVENT-LEDGER`. If a booklet states a fact, the row must identify its `F/E` source. If a booklet contains a lie, a mistake or an omission, the row must state what really happened and why the player says or believes otherwise. Reference an `I` ID only when the player's knowledge, stake, objective or choice can materially help test, support, misdirect or resolve that inference; do not give the player the final answer.

## Hand off

Pass the private **Character Booklets** and the separate DM-only character key forward:

- **Host design:** use the `I` links, objectives, knowledge boundaries, named interactions and consequential decisions to plan rounds and record outcomes.
- **Evidence design:** use the `F/E/I` links, known facts and sources to identify useful testimony, corroboration, concealment and fallback routes. Do not assign clue IDs or release times here.
- **Solution design:** use the actual-fact column plus `F/E/I` references to distinguish the fixed truth from lies, beliefs and omissions.

Any change to a relationship, knowledge boundary, lie, objective or source must be applied to the affected booklet and the DM-only key, then propagated to the host, evidence and solution sections that use it.

## Quality check before handoff

Do not hand off until all checks pass:

- The cast contains exactly the requested 4, 5 or 6 player roles, excluding the DM.
- Player IDs, names, public identities, relationships and `F/E/I/T` references match the released story canon.
- Every role has unique useful information, a secret or conflict, an achievable objective and a named first interaction.
- Every `I` that can be advanced by character knowledge or action has a plausible player-side route without disclosing the final answer.
- Every structural theme has a concrete player access or interest route to its released player-visible trace.
- Several roles have plausible reasons for suspicion, questioning or disagreement grounded in the design.
- No opening booklet reveals the full explanation or information that did not exist at the opening.
- Direct observations, reports, beliefs, lies and unknown facts are clearly separated.
- Each objective has an observable success test and a meaningful chance to fail or conflict.
- Each role makes or can influence a consequential decision; no role exists only to fill the player count.
- Every later clue and another player's secret stays out of the opening text unless prior access is established.
- The DM-only key and all booklets agree; every change is propagated to every affected section.
