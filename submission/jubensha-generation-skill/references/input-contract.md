# Input contract

Receive the user's labelled lines and pass the validated themes, count, setting and tone to story design and all later stages.

Use one labelled line per field. The labels below are literal, including their spelling. The default applies only to the optional field.

| Label | Meaning | Accepted value | Required | If missing |
|---|---|---|---|---|
| Theme items: | The three assessment items to integrate | Three nonempty theme phrases in their given order, separated by " / " | Yes | Request the three items before generating. |
| Number of players: | Number of player characters, excluding the DM | One integer, 4, 5 or 6 | Yes | Request the count before generating. |
| Setting: | Where the game takes place; may include the period | Nonempty free text | Yes | Request the setting before generating. |
| Tone: | Desired mood of play | Nonempty free text when supplied | No | Use a serious suspense tone. |

If a required line is blank, treat it as missing. If a value is invalid or a label is repeated or unsupported, identify it and request a corrected input. The user supplies the chosen trio directly. No lookup is required.
