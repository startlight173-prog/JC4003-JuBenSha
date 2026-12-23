# Input contract

Receive the user's labelled lines and pass the validated themes, count, setting and tone to story design and all later stages.

Use one labelled line per supplied field, in any order. Match the labels below exactly, including capitalization and the colon. Read the remainder of each line as its value and ignore surrounding whitespace. Ignore empty lines between fields.

| Label | Meaning | Accepted value | Required | If missing |
|---|---|---|---|---|
| Theme items: | The three assessment items to integrate | Three nonempty theme phrases in their given order, separated by " / " | Yes | Request the three items before generating. |
| Number of players: | Number of player characters, excluding the DM | One integer, 4, 5 or 6 | Yes | Request the count before generating. |
| Setting: | Where the game takes place; may include the period | Nonempty free text | Yes | Request the setting before generating. |
| Tone: | Desired mood of play | Nonempty free text when supplied | No | Use a serious suspense tone. |

An omitted required field or a required value containing only whitespace is missing. An omitted `Tone:` gets the default; a supplied `Tone:` with an empty value needs correction. A repeated field (even with the same value), an unrecognized label, an unlabelled nonempty line, a malformed theme list or a player count outside the three listed values also needs correction. Collect all detected issues in one reply. Identify the affected labels or lines and the expected format, then wait for a corrected input before generating any game material.

The three theme phrases come from the user's chosen set. Preserve the supplied wording and order. The group verifies its choice against the course list before running the Skill.
