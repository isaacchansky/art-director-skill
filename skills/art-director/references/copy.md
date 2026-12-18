# Words on the design

A model reaches for phrasing that fits the most pages, so the specific has to come from the input (the brief, the client's words), never from style. Every banned habit below comes with the positive move that replaces it.

## Basics

- **Read the opening in three seconds.** Keep any wording the user approved. Name the subject, and add one fact the picture can't show. One short paragraph at most. Cut slogans and setup questions.
- **Move the detail down.** One example carries the idea. Prices go with their terms, where people choose.
- Use plain, familiar verbs in the reader's language, and localise dates, times and prices.
- **Buttons.** 2 to 4 words naming the action and the object. "Send" must send. Each label makes sense read alone.
- Keep limits beside the actions they limit. Errors say what changed and give the smallest fix.
- Check every date, count and total. Label sample data as sample data.
- **No placeholders.** Write finished copy everywhere. Where the brief lacks a fact (an outcome, a figure, a timing, a quote, a customer), write a realistic sample that fits the client, and list it in the handover as *sample, replace before publishing*. Samples never quote real public figures, never name real companies as customers, and never claim awards or certifications.

## Interface copy

For app screens, forms, dashboards and any state from `states.md`. Adapted from the `articulate` skill in ghaida/intent (CC0).

### Buttons and actions

- **One main action per screen.** Name it with a specific verb for what the *user* does, not the system: "Create project", not "Submit"; "Send message", not "Process"; "Save changes", not "Update".
- **Secondary actions** ("Save as draft", "Import from file", "Skip for now") are visible but clearly lesser. **The way out** ("Cancel", "Back", "Maybe later") is findable but quiet; never hide it.
- **Destructive actions name the consequence,** and the words match the weight: "Delete" < "Delete project" < "Permanently delete this project and its 24 files". The confirm button repeats the verb ("Delete project"), never just "OK" or "Confirm".

### Errors (three parts)

1. **What happened**, specifically: "This file is larger than 25 MB", not "Upload failed".
2. **What it means for you**, briefly, and only when it matters: "Your changes haven't been saved."
3. **What to do:** "Choose a smaller file, or compress it first." If nothing can be done, say so honestly: "We're fixing it. Your data is safe."

The tone scales with severity:
- A **field error** is short and sits beside the field ("Enter an email like name@example.com").
- A **system error** is honest about timing ("This usually clears in a few minutes").
- A **data-loss warning** is direct without panic.

Never:
- write "An error occurred" or show a bare error code
- blame the user ("You entered an invalid email" becomes "That doesn't look like an email address")
- use jargon ("Request entity too large")
- fill the screen with red for one problem
- clear the user's input

### Empty states

Each one gets a message, one main action and a way out. Never a blank area.

| Kind | Say | Example |
|---|---|---|
| **First use** | What will appear here and why it's worth it, then the first step | "Your invoices will live here. Create one to send it in under a minute." [Create invoice] |
| **No results** | What was searched, and how to widen it | "No projects match 'brandng'. Check the spelling or clear filters." [Clear filters] |
| **All done** | A brief acknowledgement, then a useful next step | "All caught up. Review what's scheduled for tomorrow?" |
| **Couldn't load** | What happened and when to retry | "We couldn't load your messages. Check your connection and try again." [Retry] |

### Small text

- **Field labels always show,** above the field. Placeholders show a format or an example ("MM/DD/YYYY", "e.g. Lisbon"), never the label.
- **Helper text** states limits before the error happens ("8 characters or more").
- **Confirmation dialogs:** the title names the action as a question ("Delete this project?"); the body states the consequence and who's affected; the buttons are the verb and "Cancel".
- **Success messages** say what happened and offer the next step: "Invoice sent to Ana Ruiz. View invoice". Not "Success!"
- **Loading** is specific when the wait is long: "Uploading 2 of 5 files…", "Usually takes about 30 seconds".
- **Progress** names the step and the total: "Step 2 of 4: Choose a plan".
- **Tooltips** carry extra information only. Anything needed to finish the task belongs on the screen. Keep them under 150 characters, and show them on focus as well as hover.
- **Text expansion.** Leave room for German or Finnish to run 30–40% longer in buttons, labels and headings. Sample dates, numbers, prices and addresses use the client's local format.

## Old tells (replace each with the fact it stands in for)

- **Words:** delve, tapestry, testament to, realm, embark, beacon, myriad, plethora, meticulous, elevate, unlock, unleash, empower, harness, supercharge, seamless, effortless, cutting-edge, revolutionary, transformative, holistic, next-level, world-class, best-in-class, game-changing, state-of-the-art, bespoke, synergy, leverage, reimagine, powerful, robust, nestled, unparalleled. A word that is literal for the trade stays (a climbing harness, bespoke tailoring), and so does a brand name.
- **Capped words** (fine when literal): innovative, streamlined, curated, high-quality, hassle-free, unforgettable.
- **Stock lines:** "In today's fast-paced world", "Unlock the power of", "The future of X is here", "Say goodbye to", "Whether you're A or B", "Join thousands of", "Trusted by teams worldwide", "Ready to transform your X?", "Look no further", "X made simple", "at your fingertips", "It's not just X, it's Y", "X, reimagined", "from startups to enterprises".
- **Residue:** lorem ipsum, "[Company Name]", placeholder logos, "Sarah J., Marketing Manager", a stale © year, and markdown symbols on the page.
- **Shapes:** an -ing rider tacked on (", ensuring a smooth start"), a question answered at once ("The result? …"), a colon reveal, and "serves as" or "stands as" where "is" would do.
- **Punctuation:** em dashes everywhere, exclamation marks in body copy, emoji bullets, and an arrow after every link.
- **Dead metaphors:** landscape, ecosystem, journey (unless it's travel), "in the X space", hub, "where X meets Y", "in the heart of", "a unique experience".

## Newer tells (they look like good copy)

- **The house voice.** Warm, wry, modest and a little literary, for every client. Choose a register for *this* client instead.
- **Specifics used as decoration** ("Batch No. 047", "38% fewer re-runs"). A sample fact earns its place by doing a job the design needs (a price where people choose, a quote beside its result), not by sounding specific. Every sample goes in the handover list.
- **Stat strips.** Put each number in the sentence it proves.
- **Two-fragment headings** ("Twelve rooms. Three ways to stay.") and number-pair headings: one per design at most.
- **Contrast frames** ("X isn't a slogan here", "rather than", "instead of", "without the"): two at most. State the positive fact.
- **Negation runs** ("No forms, no back-and-forth"): one, only if the reader can check each item.
- **Virtue words about ourselves:** honest, calm, quiet, genuinely, truly, simply, thoughtful, intentional. Show it with a fact instead.
- **The dry closer** at the end of every paragraph. End on information instead.
- **Footer sign-offs** ("Made in Rotterdam, fired at 1,260°"). The footer holds the legal row only.
- **The origin template** ("In 2014, two friends found an old hardware store…"). Use the real story, or no story section.
- **Polished testimonials,** three of them, each a little story with a number. Use none unless the brief gives them word for word.
- **The default cast:** Priya, Marcus, Dana, Aisha, Maya, Theo, Sarah J.; Acme, Northwind, Lumen, Nimbus, Apex, Halcyon; Portland, Copenhagen, Lisbon. Take names from the brief, or ones that fit the place and generation.
- **The section template:** eyebrow, claim heading, short lede and three cards, in every section. Shape each section from the reader's question instead.
- **Labels above headings** (eyebrows, kickers, chapter numbers): none. The heading names its own part.
- **Proof figures** ("3x faster", "98% satisfied"): only figures the brief gives, with units, in a sentence.
- **Perfect evenness.** Spend words where the brief knows most. One section may run long and another be two lines.
- **The category as the hero** ("Small-class yoga studio in Brooklyn") is true of every rival. Pick a hero form on purpose and put the category in the lead.
- **The close repeating the ask** ("Book a free class" over a "Book a free class" button). The close says something new.
- **One phrase in three headings.** Each heading names its own part.
- **Process talk** ("Below, you'll find", "Here are 3 reasons"). The design never talks about itself.

## Over-correction

| Rule | Habit it breeds | Counter |
|---|---|---|
| No em dashes | Comma splices, only full stops | Colons, brackets, semicolons where natural |
| No "not X but Y" | "rather than", "instead of" | State the positive fact |
| No hype | Calm words: quietly, steady, honest | A fact in place of any adjective |
| Avoid threes | Everything in pairs | List as many items as there are |
| Be specific | Decorative numbers | The brief's facts, or flagged samples only where the design needs them |
| Short sentences | A drumbeat of fragments | One sentence per section may run long |
| Add personality | A joke in every section | Spend humour in the microcopy |

**Not tells (leave them alone):** perfect grammar, plain "is" and "has", a list of three when there are three things, title case in the client's own house style, and the client's own words.
