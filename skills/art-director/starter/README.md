# Design notes

Rules Claude reads before every design made with the art-director skill, and adds to when you approve feedback.

- `general.md`: rules for every project.
- `clients/<client>.md`: rules for one client, project or topic. The file name is the client's name in lower case with dashes (e.g. `clients/atria.md`). Copy `clients/_template.md` to start one, or ask Claude to.

Order of priority when rules disagree: what you say in the chat > the client file > general.md > the skill's built-in rules.

Edit these files freely. Keep each rule to one line under the right heading. Claude adds new rules with the date, e.g. `- No drop shadows on cards (2026-12-17)`.

This folder can live anywhere and have any name. The skill remembers its location once you approve the skill update it offers. If you move or rename the folder, tell Claude where it went, and it will offer to update the saved location.
