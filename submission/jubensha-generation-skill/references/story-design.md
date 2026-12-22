# Story design and public opening

Use this module after the input is valid and before any private character material is written. Its purpose is to turn the themes, player count, setting and tone into one fresh, stable story canon. Every later module must use the facts recorded here without silently changing them.

## 1. Build a fresh story core

Derive all proper names, relationships, places, clocks, physical constraints and major events from the current input. Do not reuse a protagonist, incident, mechanism, clue or solution merely because it appeared in an earlier run or example.

Choose one central incident and one hidden truth. Make the incident specific enough that the characters have an immediate reason to investigate together. Give the hidden truth a concrete causal chain:

`underlying conflict → motive or reason → preparation/action → mechanism → observable consequences`

Separate three layers:

1. **Objective past:** what actually happened; this remains fixed in every ending.
2. **Opening account:** what is publicly believed or claimed at the start.
3. **Ending variables:** choices, alliances, disclosures and consequences that may change after the central truth is established.

Multiple endings may change responsibility for later decisions, reconciliation, exposure, punishment, success or loss. They must not change the objective past.

The setting must constrain access, travel and evidence. The tone may shape narration, stakes and social pressure, but must not excuse a gap in time or access.

## 2. Freeze the canonical facts

Before writing prose, create a table headed `CORE-FACTS`. Use one row per numbered fact. Fill every cell; do not write a conclusion as a fact unless it can be supported by events or observations.

| ID | Kind | Canonical statement | Established by | Must players infer it? |
|---|---|---|---|---|
| F1 | Central truth | One sentence stating what actually happened | E IDs or direct causal explanation | Yes |
| F2 | Responsible party or hidden cause | Who or what produced the central incident, or the concealed cause | E IDs | Yes |
| F3 | Motive or underlying conflict | A concrete reason, pressure, need, fear, loyalty or disagreement | Character relationship plus E IDs | Yes |
| F4 | Mechanism | How the incident was caused, concealed or mistaken | E IDs | Yes |
| F5 | Incident time | One exact clock time or one unambiguous time window | E IDs | Yes |
| F6 | Incident place and access | Exact location, route and who could enter | Physical constraint plus E IDs | Yes |
| F7 | Consequence | Harm, disappearance, loss, rupture or other unresolved effect | E IDs | Yes |
| F8 | Fixed past | Any additional fact that every ending must preserve | E IDs | As needed |

Record exactly one answer for F1–F7. If two explanations are plausible, choose one as objective truth and record the other only as a belief, suspicion, cover story or mistake.

## 3. Make all three themes structural

Create a table headed `THEME-MAP`. Copy each theme phrase from the validated input without changing its wording or order.

| ID | Theme phrase | Structural function | Bound events/relationships | Player-visible trace | If removed, what breaks? | Structural? |
|---|---|---|---|---|---|---|
| T1 | Exact first phrase | Plot, mechanism, motive, timeline, clue system, relationship, secret or solution | E/P IDs | At least one observable trace | Name a specific event, inference, clue or relationship that would fail | Yes/No |
| T2 | Exact second phrase | As above | E/P IDs | At least one observable trace | As above | Yes/No |
| T3 | Exact third phrase | As above | E/P IDs | At least one observable trace | As above | Yes/No |

At least T1 and T2, or any two of the three themes, must receive **Yes** and must affect the causal structure. The third theme must still have a clear purpose in atmosphere, character choice, evidence, relationship or consequence; a passing mention is not enough.

Use the removal test literally. Do not accept an entry such as “the room contains [theme].” State the event, relationship or inference that would cease to work. Make every structural theme leave at least one observable trace so that D can connect it to evidence and C can give a player a reason to notice it.

## 4. Assign a meaningful player roster

Create a table headed `PLAYER-ROSTER` with exactly the validated number of players. Exclude the DM.

| ID | Name | Public identity | Relationship to incident | Unique stake or conflict | Public reason to take part |
|---|---|---|---|---|---|
| P1 |  |  | Direct, indirect or investigative | A distinct interest that can affect play | Why this person cannot simply leave |

Every player must have a concrete connection to the central incident or to another player's stake. Do not add a character only to reach the requested count. When the input changes between 4 and 6 players, redistribute responsibilities and relationships rather than retaining a fixed cast with unused or invented extras.

The roster table is public-safe. Do not place secrets, hidden actions, private knowledge or final-solution explanations here.

## 5. Freeze the event ledger

Create a table headed `EVENT-LEDGER`. Include as much prehistory as the solution needs, then order every event chronologically. Use E0 for relevant prehistory and E1 onward for the current incident and investigation.

| ID | Actual time/order | Place and access | Actors and affected people | Actual action and consequence | Observable trace | Direct witnesses or record | People with access | Knowable by P IDs and route | Public at opening? |
|---|---|---|---|---|---|---|---|---|---|
| E1 | Exact clock time or unambiguous sequence | Room, route, locked/open state | P IDs and non-player actors | What happened; distinguish action from later claim | What a player could see, hear, touch or read | Named witness, sensor, document or none | Who could physically know | Direct witness / saw trace / heard secondhand / inferred / cannot know | Yes/No; if yes, quote the public-safe version |

For every route in the knowledge column, name a source such as direct observation, a document, a physical trace, another person's account or a deduction. Do not say that a character “just knows.”

When objective action and opening claim differ, label the claim as unverified in the public opening. C may later assign a deliberate lie, omission or mistaken belief, but the story canon must preserve both the actual event and the claimed event.

Check the ledger against physical reality before handoff:

- incident time is identical in every event that refers to it;
- each event can finish before the next dependent event begins;
- travel, communication, opening and locking take plausible time;
- an actor is physically able to be at each recorded place;
- a witness sees only what the place and timing allow;
- every trace is created by a listed action and is available when players encounter it;
- public facts reveal neither the hidden cause nor a private memory.

If any check fails, correct the `CORE-FACTS` or `EVENT-LEDGER` first, then update the dependent roster and theme rows. Do not patch the conflict only in the public prose.

## 6. Define the inferences players must reach

Create a table headed `INFERENCE-TARGETS`. State what players must establish to solve the central truth, not the full answer.

| ID | Required inference | Supported by fact IDs | At least two observation channels | Can be reached before final accusation? |
|---|---|---|---|---|
| I1 | Central event or hidden mechanism | F/E IDs | Two independent witnesses, traces, records or deductions | Yes/No |
| I2 | Responsible party or hidden cause | F/E IDs | Two independent channels | Yes/No |
| I3 | Motive or underlying conflict | F/E IDs | Relationship evidence plus another channel | Yes/No |
| I4 | Exoneration of a plausible alternative | F/E IDs | Evidence that explains the misleading appearance | Yes/No |

Every essential `Yes` inference must have more than one possible observation channel before the final accusation. The channels may include physical traces, documents, testimony, access records or a character's voluntary disclosure, but the truth must not rely solely on the culprit confessing or on DM-only information.

The final solution may explain what the observations mean. It may not introduce a new essential event, location, time, relationship or mechanism.

## 7. Write the public opening

Assemble the public opening only after the canon is internally valid:

### [Title]

- **Setting:** Use the requested setting without contradiction.
- **Tone:** Preserve the requested tone; if it was omitted, use serious suspense.
- **Background:** Give the public history needed to understand the immediate situation.
- **Central incident:** State the event as observed or reported, not its hidden explanation.
- **Public character roster:** List exactly the requested number of players with P IDs and public identities.
- **Opening question:** Tell the players what urgent uncertainty they must resolve and why they must act now.
- **Themes:** Mention all three theme items naturally when relevant. Do not expose their hidden structural explanations.

The opening must make every listed character relevant and must not reveal the responsible party, hidden mechanism, private motives or solution.

## 8. Validate and hand off

Before releasing the story canon, confirm all of the following:

- [ ] All three input themes appear verbatim in `THEME-MAP`; at least two are structural and all three have a clear purpose.
- [ ] `CORE-FACTS` contains one coherent past with one exact incident time and place.
- [ ] The motive, mechanism, access and consequences form one causal chain.
- [ ] `PLAYER-ROSTER` has exactly the requested player count and no filler role.
- [ ] Every event refers only to assigned P IDs or explicitly labelled non-player actors.
- [ ] Time, location, access, witnesses and knowledge routes are compatible.
- [ ] Each essential inference has at least two observation channels.
- [ ] The objective past can remain fixed while endings vary in choices and consequences.
- [ ] The public opening is complete, public-safe and free of the solution.
- [ ] The story and mechanism were generated for this input rather than copied from another run.

Release the canon with these headings, in this order:

1. `INPUT-ECHO`: the validated theme items, player count, setting and tone.
2. `CORE-FACTS`
3. `THEME-MAP`
4. `PLAYER-ROSTER`
5. `EVENT-LEDGER`
6. `INFERENCE-TARGETS`
7. `PUBLIC-OVERVIEW`

**Hand off to C:** use the player roster, public opening and event ledger to assign each player's private knowledge, objectives and reasons to interact. Use only knowledge routes recorded in the ledger.

**Hand off to D:** use the core facts, required inferences and event ledger to allocate clues and build the solution. Every essential inference must be traceable to player-obtainable information.

**Change control:** if a time, place, participant, relationship or core fact changes after handoff, issue a revised story canon and identify every affected F, P and E ID. Later modules must replace the stale fact rather than preserve both versions.
