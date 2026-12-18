# States and the worst case

Read this when designing app screens, dashboards, forms, flows or any component with data. Marketing pages skip it, except for their forms. Adapted from the `fortify` skill in ghaida/intent (CC0) and Emil Kowalski's `break-ui` (MIT).

A design that shows only the happy path with perfect data isn't finished. Real screens spend much of their life empty, loading, failing or overflowing, and these states are where the design is judged.

## The nine states

For each state, decide three things: **what the user sees, what they can do, and how they recover or move on.**

| State | What it is | Design it so that |
|---|---|---|
| **Default** | Normal data | Data is typical, not ideal: varied name lengths, a few unread, one overdue |
| **Empty** | Nothing yet, no results, all done, or couldn't load | It explains why it's empty and offers one main action and a way out (see `copy.md` › Empty states). Never a blank area. |
| **Loading** | First load, refresh, submitting | Skeletons match the real layout's shapes, a submitting button shows progress in place, and a long wait says how long |
| **Partial** | Some loaded, some pending, some failed | Each block shows its own status; one failed widget never blanks the screen |
| **Error** | Validation, system, network, permission, timeout | The message sits next to the cause, the input is kept, and there's a retry or fix (see `copy.md` › Errors) |
| **Success** | The action completed | It says what happened and what's next; a destructive action offers undo |
| **Offline** | No connection | It shows what still works and what's queued, with a quiet banner rather than a wall |
| **Disabled** | Not available right now | It says why and what makes it available; never a grey button with no explanation |
| **Overflow** | Too much: long names, 500 items, 40 columns | It truncates with a full value on hover or focus, paginates or virtualizes, and keeps counts and totals in view |

## On the canvas

- **When.** Build the states row when the request is a flow, an app or a dashboard. For a single mockup screen, offer it in one line at handover instead. The worst-case pass applies to every screen that holds data.
- **States row.** For each key app screen, add a row of state artboards to its right, under a `title1` note such as "Inbox · states". Always include **empty, loading, error and success**. Add partial, offline, disabled or overflow where the screen has them. Give each artboard a `title` like "Inbox — empty (first use)".
- **One state switch.** Where one interactive artboard is clearer than many, add a `state` tweak in `data-props` (`default` | `empty` | `loading` | `error` | `success`) and switch it with `<sc-if>`.
- **Components** (a card, a table, a form) get a single artboard showing their states side by side, labelled.
- **Same skeleton.** Every state keeps the default view's layout; only the content area changes, so nothing jumps between states.
- **Motion.** State changes use the timings in `motion.md` § 2: 150–250 ms crossfades, and skeleton shimmer only if loading takes over a second.

## The worst-case pass

Before handing over an app screen, feed it bad data in your head (or in an `overflow` artboard) and fix what breaks:

- **Names and text:** a 40-character name; a one-letter name; an unbreakable email such as `bartholomew.featherstonehaugh@consultancy-international.co.uk`; a German label 30–40% longer than the English one; Arabic or Chinese text.
- **Numbers:** 0, 1, 1,000,000, a negative number, and a price with more digits than expected. Use tabular numbers.
- **Lists:** zero items, one item, 500 items.
- **Missing fields:** no avatar, no photo, no description, no date.
- **Fix it in the design itself:** truncate with an ellipsis plus the full value on hover or focus, let text wrap where it's readable, set `min-width: 0` on flex children, and give tables their own horizontal scroll box.

## Handover

List the states designed for each screen, and any state left out with the reason (for example, "Offline: not applicable, the app is desktop-only").
