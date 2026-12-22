# Character generation

## Inputs and invariants

**Receive** the requested player count and tone, public roster, canonical events `E1...`, witness observations, opening public facts and core truth from story design. Keep the assigned player IDs `P1...`, names and public identities unchanged.

Generate exactly the requested number of players, either 4, 5 or 6. The DM is separate and does not count as a player. Treat each input as a new cast: do not remove a fixed character to produce a smaller game or add a filler character to produce a larger one.

Every role must have all five of these contributions:

1. A distinct relationship or stake tied to a named event or player.
2. Useful private information that other players cannot obtain from the public opening.
3. A secret, mistaken belief, deliberate lie or concealment that creates a reason to talk or negotiate.
4. A personal objective with an observable success condition.
5. A consequential choice that can affect another player, the evidence flow or the ending.

Information must be distributed across the cast. Different players should hold different observations, relationships and goals, and no opening booklet may reveal the complete explanation.

## Knowledge boundaries

Use only information that the character could have obtained before the opening according to the canonical timeline. For every role, separate:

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
2. Provide at least one piece of private information that is useful for testing an inference or challenging another account. Keep the information compatible with the witness observations in the canonical event table.
3. Give the role a secret, conflict, unreliable account or difficult choice that can motivate cooperation, concealment, accusation or defence. Several characters should have a plausible reason to be suspected or questioned, but only the fixed core truth may govern what actually happened.
4. Give the role an achievable personal objective and state the exact action, disclosure, protection, recovery or decision the DM can observe to judge success. Also identify at least one way the objective can fail or conflict with another player's objective.
5. Name the first player the character should approach, what they want to ask or exchange, and what they may choose to reveal or withhold.
6. Give the role at least one decision that could affect the evidence flow, another player's objective, an alliance or the eventual ending. Keep the exact clue IDs and release schedule for the host and evidence stages.

## Character Booklet template

Generate one separately distributable private booklet for every player:

```text
### P[number] - [Name]

**Public identity:** ...
**Background:** ...
**Relationships:** ...
**What you know at the opening:** [fact] - [event, person or source]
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

| Player | Relationships and stake | Known fact and source (event or person) | Unknown or inaccessible facts | Secret, false belief or deliberate lie and actual fact | Objective and observable success test | Named interaction and question | Consequential decision |
|---|---|---|---|---|---|---|---|

For each row, reconcile the known facts against the canonical event table. If a booklet states a fact, the row must identify its source. If a booklet contains a lie, a mistake or an omission, the row must state what really happened and why the player says or believes otherwise.

## Hand off

Pass the private **Character Booklets** and the separate DM-only character key forward:

- **Host design:** use the objectives, knowledge boundaries, named interactions and consequential decisions to plan rounds and record outcomes.
- **Evidence design:** use the known facts and sources to identify useful testimony, corroboration, concealment and fallback routes. Do not assign clue IDs or release times here.
- **Solution design:** use the actual-fact column to distinguish the fixed truth from lies, beliefs and omissions.

Any change to a relationship, knowledge boundary, lie, objective or source must be applied to the affected booklet and the DM-only key, then propagated to the host, evidence and solution sections that use it.

## Quality check before handoff

Do not hand off until all checks pass:

- The cast contains exactly the requested 4, 5 or 6 player roles, excluding the DM.
- Player IDs, names, public identities, relationships and event references match story design.
- Every role has unique useful information, a secret or conflict, an achievable objective and a named first interaction.
- Several roles have plausible reasons for suspicion, questioning or disagreement grounded in the design.
- No opening booklet reveals the full explanation or information that did not exist at the opening.
- Direct observations, reports, beliefs, lies and unknown facts are clearly separated.
- Each objective has an observable success test and a meaningful chance to fail or conflict.
- Each role makes or can influence a consequential decision; no role exists only to fill the player count.
- Every later clue and another player's secret stays out of the opening text unless prior access is established.
- The DM-only key and all booklets agree; every change is propagated to every affected section.
