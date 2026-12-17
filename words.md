# Words

How Agama writes its text, from button labels to error messages, and where
the rules come from. It applies [the principles](principles.md), above all
[plain words, in every language](principles.md#7-plain-words-in-every-language).

## At a glance

- [Sources](#sources): the SUSE style guide first, then the Inclusive Naming
  Initiative, then PatternFly, and Agama's own rules on top.
- [Inclusive language](#inclusive-language): a term that excludes or
  distracts is replaced by one that says what happens.
- [Example: "abort"](#example-abort): why Agama never uses it, and what it
  says instead.
- [Agama's own rules](#agamas-own-rules): buttons say what they do, reports
  what will happen, links where they go, all in plain words that translate
  well.

## Sources

When a wording question comes up, look for the answer in this order:

1. **The [SUSE Documentation Style Guide][suse-style]** for language:
   spelling, capitalization, terminology and inclusive language.
2. **The Inclusive Naming Initiative's [evaluation framework][ini-framework]**
   for any term the SUSE guide does not cover. The guide itself sends
   readers there.
3. **PatternFly's [content design guidelines][pf-content]** for UI text the
   SUSE guide does not cover, such as button labels or empty states.
4. **[Agama's own rules](#agamas-own-rules)** on top, kept to what is
   specific to an installer.

*Why:* SUSE has worked on how its products speak for many years, and it
already covers SUSE software: it asks for sentence case in it, as Agama does.
Following it saves the team from settling the same questions again, and
keeps Agama reading like the rest of SUSE.

## Inclusive language

Replace a term that is charged outside technology, needlessly violent, or
less clear than a plain word, as the [evaluation framework][ini-framework]
asks. A term that fails the first test is replaced, whatever else speaks for
it. The initiative's [word lists][ini-lists] record the terms already
evaluated.

*Why:* the right word costs nothing, and the wrong one pushes people away
from a tool they are about to trust with their machine.

## Example: "abort"

The initiative lists [abort][ini-abort] among the terms to replace: its
meaning outside technology is direct and charged, and it adds no clarity a
plainer word lacks. So Agama names what actually happens instead:

| Situation | Say | Not |
| --- | --- | --- |
| The user stops something they started | Cancel | Abort |
| Something is running and can be stopped | Stop | Abort, Kill |
| The installation cannot go on | Installation failed | Installation aborted |
| The outcome of the user stopping it | Canceled by user, Interrupted by user | Aborted by user |
| Leaving a dialog without doing anything | Close | Abort |

"Kill" is no replacement either: the initiative lists it as unsuitable.

## Agama's own rules

- **Short labels inside a form, full ones on their own.** "Name", not
  "Connection name", inside a connection form. Breadcrumbs, links and row
  buttons name their object: "Edit connection", "Configure sda".
- **Controls instruct, reports describe:** "Delete" on the button, "To be
  deleted" in the report, never worded as already done. Each act has one verb
  and one noun everywhere ("actions", never "changes").
- **What to enter is in the present tense; what a choice will do is in the
  future.** A hint that gives the format, a rule or an example uses the
  present tense. A text that tells what happens because of a choice, to the
  disks, the data or the installed system, uses "will". For example,
  "Letters, digits, hyphens and dots only." or "Like /home, /var/lib or
  swap.", but "All disk content will be deleted." or "The Trusted Platform
  Module (TPM) will verify the integrity of the system on each boot…".
  *Why:* nothing happens until the installation starts or the user confirms;
  every screen edits a plan. "Will" tells the user a consequence is planned,
  not done yet, which matters most when it deletes data or runs later on the
  installed system. A rule for what to enter has no consequence, so the
  present tense is enough.
- **A link is named after where it goes,** not after what it reports: "Go to
  storage settings" on an alert about storage, not "Invalid settings". Danger
  color goes on the statement, not on the link.
- **A control that shows more names what it shows:** "Show technical
  details", "Show 3 subvolume actions". Avoid a bare "Show more" wherever
  possible: a screen reader user moving from control to control hears it
  with no context, and can't tell several of them apart.
- **Every place a sentence names is a link to it,** like "Uses" and "Used by"
  between devices.
- **Repeat only when it helps:** to keep the user oriented (a side panel
  repeats the name of its row), to spare remembering (a summary in the list,
  the details in the panel), or for a different task. Repetition hurts when
  it adds noise, shows one action twice, can drift out of sync, or makes a
  screen reader say the same thing twice. No intro paragraph restates the
  table below it.
- **Error messages say what is wrong with that field and how to fix it,**
  next to it, and are tied to it so a screen reader reads them with the
  field. An error takes the place of the help
  ([Forms](structure.md#forms)), so it has to stand on its own:
  - **A rule the help shows is one phrase, used in the help and again in
    the error,** followed by the fix when one can be named: "An IPv4
    address, like 192.168.1.1.", "From 0 to 4094.", 'Letters, digits and
    dots only. Remove ":".'. Up to three characters are named, in the order
    typed, and a space is "Remove the spaces.".
    *Why:* the help is gone once the error replaces it, so the rule comes
    back, and the fix names exactly what to change. One phrase means one
    translation, and "Remove" is the same everywhere. The fix is text, not
    a link: only the user knows what a character should become.
  - **A rule left out of the help, because users rarely break it, starts
    with "Must",** without naming the field: "Must begin and end with a letter or a digit.", "Must match the
    password.". A length still gets its fix: "Up to 12 characters. Remove at
    least 2."
    *Why:* the error always sits under its field and is read after its
    label. GOV.UK starts its errors with the field name because they also
    show in a summary at the top of the page, far from the fields.
  - **When a required field is still empty on submit, its error says what
    to do:** "Enter a value." for a typed field, "Select an option." for a
    choice, "Add at least one entry." for a typed list, "Select at least
    one option." for several choices. Never "is required".
    *Why:* the user tried to go on without it, so the error points at the
    field and says what's missing. As a help, the same words would tell
    nothing new: every field without "(optional)" needs a value. "Is
    required" is vague: it states a fact without saying what to do, and it
    tells the user nothing new either, since "(optional)" already marks the
    only fields that may stay empty. "Enter a value." ends in an action, like
    "Remove …", and follows GOV.UK's "Enter …". GOV.UK names the thing to
    enter because its errors also show in a summary away from the field.
    Ours sit under the field, so the field already says what the value is.
  - **No "valid" or "invalid":** "An IPv6 address.", not "A valid IPv6
    address.".
    *Why:* a value that is not a valid IPv6 address is not an IPv6 address
    at all, so the word adds nothing.
  - **A format gets an example when one helps,** after "like", as part of
    the rule: "A size with a unit, like 20 GiB.". No separate "E.g." line.
  - **One rule per message,** no "X, or Y" combinations, so each message
    names only what the user did. When several rules are broken, the one
    about characters comes first, since fixing it may fix the length too.
  - **Limits name the allowed value:** a length gets the fix, "Up to 12
    characters. Remove at least 2.". A number out of range has none to name:
    "From 4 to 30 seconds.".
    *Why "Remove at least 2":* "Remove 2." alone reads as "delete the digit
    2". "Now 14" makes the user do the subtraction. "2 too many", as GOV.UK's
    character count says it, is short but cryptic.
  - **Rules are short sentences,** such as "Letters, digits and dots only."
    or "Up to 12 characters.", in the help and in the error alike.
  - **One line, with a period:** the help and each error fit on one line
    under the field at the usual width. Every message ends in a period, as
    SUSE [ends its sentences][suse-sentence-end].
    *Why:* a message that fits on one line is read at a glance. On a phone,
    in a narrow panel or at 400% zoom, a line wraps, and that is fine: the
    message stays the same.

  The label, the help and the errors use the same word.
- **A control's accessible name includes its visible label, word for word,**
  so voice control finds it by what the user sees. Added context, such as
  "Hostname" in "Hostname mode", goes around the label, never in place of
  it.
- **Plain words, not symbols or internals.** "At least 5 GiB", not "≥". No
  internal names ("space policy"). Outcomes rather than mechanisms. Never
  "the control below".
- **A range is written in words, not with a dash:** "From 4 to 30 seconds.",
  not "4-30 seconds".
  *Why:* screen readers read a dash in a range badly. In Agama's own
  installer, Orca with eSpeak NG reads "0–4094" (en dash) as `zero four
  thousand ninety-four`, one number, and "4-30" as `four dash thirty`. "From 4
  to 30" reads as written. CSUN's Universal Design Center [found the
  same][csun-dashes]: "May 14-20, 2022" is read as `May 1420, 2022`. The range
  also has to read on its own when it's reused as the error, and words can be
  translated where a dash can't. GOV.UK's [style guide][govuk-dates] says the
  same: "use 'to' in date ranges and not hyphens, en rules or em dashes".
- **Simplified English in labels and actions, full sentences in
  explanations.** Buttons, menu entries, column headers and table cells drop
  the words that carry no meaning, such as articles: "Add connection", not
  "Add a connection". Descriptions, help and messages are full sentences.
  *Why:* a label is read at a glance, and an explanation is read to be
  understood. GOV.UK's [writing for user interfaces][govuk-ui-writing] says
  the same: "Do not follow strict grammar conventions if it makes things
  clearer not to."
- **Counts are always digits, even 1:** "1 partition", "2 partitions", "Up to
  3 partitions". Never "A partition" or "Some partitions".
  *Why:* a count in a table is compared down the column, and a mix of words
  and digits hides that the values are the same kind. GOV.UK's
  [style guide][govuk-numbers] writes "one" in prose, but uses the numeral in
  "another situation where using the numeral makes more sense".
- **Text in another language is marked with its language,** such as each
  entry in the language list.
- **Sentence case.** Whole sentences, never stitched together from pieces.
- **Titles don't end in a period.** Headings, dialog titles and alert titles
  alike. A question mark stays when it matters.
- **A note for translators only when the string needs one:** when the
  English leaves something unsaid that the translator can't tell from the
  string itself. "Cancel" or "Enter a value." needs none. When there is a
  note, it takes one or two plain sentences:
  - **Say what the reader must understand, not which words to use.** For
    "Letters, digits, hyphens, underscores and dots only.", where only a to
    z is accepted: "Only the English letters a to z: no accents, no ñ or ç.
    Make that clear in your language." A Spanish translator can then write
    "Letras sin tildes ni eñes".
  - **Say what each placeholder holds,** with an example: for 'Remove %s.',
    "%s is the characters to remove, already in quotes and joined, like ":"
    and "#"."
  - **Name the limits that apply:** "Keep it to one line." for a help or an
    error.

  *Why:* translators see one string at a time, without the screen around
  it, so some strings need context. Most don't, and a note on every string
  fills the code with comments nobody needs, which hides the few that
  matter.
- **A string freeze is never dodged by reusing a string from another
  context.** A string is reused only where it means the same thing in the
  same place. New text waits, tracked as a follow-up, and strings that will be
  needed are reserved early.

*Standards:* WCAG [1.3.3], [2.4.4], [2.5.3], [3.1.2], [3.3.1], [3.3.3];
SUSE style guide [Biases and inclusiveness][suse-bias],
[Capitalization of headings and titles][suse-capitalization] and
[User interface items][suse-ui] and
[End of sentence punctuation][suse-sentence-end]; PatternFly
[Punctuation][pf-punctuation].
See also Sara Soueidan on [text labels][ss-labels]; GOV.UK on
[writing for user interfaces][govuk-ui-writing] and [numbers][govuk-numbers];
and the GOV.UK Design System on [error messages][govuk-error-message].

[1.3.3]: https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html "Sensory Characteristics"
[2.4.4]: https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html "Link Purpose (In Context)"
[2.5.3]: https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html "Label in Name"
[3.1.2]: https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html "Language of Parts"
[3.3.1]: https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html "Error Identification"
[3.3.3]: https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html "Error Suggestion"
[csun-dashes]: https://news.csun.edu/accessibility/accessibility-tip-on-dashes-and-hyphens/ "CSUN: Accessibility tip on dashes and hyphens"
[govuk-dates]: https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/#dates "GOV.UK A to Z style guide: Dates"
[govuk-error-message]: https://design-system.service.gov.uk/components/error-message/ "GOV.UK Design System: Error message"
[govuk-numbers]: https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/#numbers "GOV.UK A to Z style guide: Numbers"
[govuk-ui-writing]: https://www.gov.uk/service-manual/design/writing-for-user-interfaces "GOV.UK Service Manual: Writing for user interfaces"
[ini-abort]: https://inclusivenaming.org/word-lists/tier-1/abort/ "Inclusive Naming Initiative: abort"
[ini-framework]: https://inclusivenaming.org/handbook/evaluation-framework/ "Inclusive Naming Initiative: Evaluation framework"
[ini-lists]: https://inclusivenaming.org/word-lists/ "Inclusive Naming Initiative: Word lists"
[pf-content]: https://www.patternfly.org/content-design/overview "PatternFly content design"
[pf-punctuation]: https://www.patternfly.org/content-design/grammar/punctuation "PatternFly Punctuation"
[ss-labels]: https://www.sarasoueidan.com/blog/accessible-text-labels/ "Accessible Text Labels For All"
[suse-bias]: https://documentation.suse.com/style/current/html/style-guide-db/sec-language.html#sec-bias "SUSE Documentation Style Guide: Biases and inclusiveness"
[suse-capitalization]: https://documentation.suse.com/style/current/html/style-guide-db/sec-language.html#sec-capitalization "SUSE Documentation Style Guide: Capitalization of headings and titles"
[suse-style]: https://documentation.suse.com/style/current/html/style-guide-db/index.html "SUSE Documentation Style Guide"
[suse-ui]: https://documentation.suse.com/style/current/html/style-guide-db/sec-language.html#sec-ui-item-language "SUSE Documentation Style Guide: User interface items"
[suse-sentence-end]: https://documentation.suse.com/style/current/html/style-guide-db/sec-language.html#sec-end-sentence "SUSE Documentation Style Guide: End of sentence punctuation"
