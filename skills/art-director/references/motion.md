# Motion

Read this before building any design that will be seen in a browser: pages, app screens, prototypes. Static posters and print skip it. Every number here is a Default (see SKILL.md, "How to read this skill"); reduced motion and "nothing starts hidden" are Musts.

**Scope.** Marketing pages and sites get §§ 2–3: the baseline and one signature moment. App screens, dashboards and flows get **interaction motion only**: hover, press, state changes, popovers and dialogs (§ 2's last three items and § 6's interface moves). No signature moment, and no scroll reveals on screens people use every day. Adapted from Emil Kowalski's skills (MIT, see `LICENSE-emil-skills.txt`) and taste-skill's motion references.

A design feels lifeless when nothing answers the reader and nothing on the page is worth remembering. It feels cheap when everything moves the same way. The fix for both is the same structure: **a small baseline on every page, one signature moment, and every move chosen because the content asks for it.**

## 1. The test every move must pass

Check each candidate move against all four questions. Expect to reject most of them.

1. **How often is it seen?**

   | Frequency | Verdict |
   |---|---|
   | 100+ times a day (keyboard actions, command menus, core navigation) | Never animate |
   | Tens of times a day (hover, list navigation, toggles) | Near-invisible only: fast and small |
   | Occasional (dialogs, drawers, toasts, sections of a page) | Standard motion |
   | Rare or once (first visit, hero, success, empty state, the signature moment) | This is where the budget for delight lives |

2. **What is its purpose?** It must be one of these: feedback (the interface heard you), spatial continuity (where it came from or went), state change (making a change visible), avoiding a jarring jump, explanation (showing how something works), or delight (rare moments only). "It looks nice" fails.
3. **Does it fit the time budget?** Interface motion stays under 300 ms. Dialogs, drawers and sheets can take up to 500 ms. Marketing and explanatory moments can run longer.
4. **Does it help or get in the way?** Data, prices and text people are reading never move for style.

## 2. The baseline (marketing pages and sites)

- **Opening move.** One entrance that moves the subject (picture, product window or display type) *and* the headline together, finished within about 900 ms. Pick one kind:
  - The picture settles from scale 1.04 to 1 while it fades in.
  - Headline lines rise out of masks.
  - The product window rises 24 px.
  - The words fade in while the picture holds still.
- **Reveals on a third to half of the sections,** never all of them. Reveal only the sections that carry a beat of the story. A reveal is 600–900 ms with 12–16 px of upward travel. Pictures only fade and rise; they never scale or clip as a routine reveal.
- **One direction and one curve per page.** Everything rises, or everything opens in place. Nothing enters from the side unless the content travels sideways (a timeline, a carousel).
*Interaction motion (all browser designs, app screens included):*

- **Hover answers in color or fill** (130–150 ms): a button's fill changes, a linked card's border and heading change, a text link draws its underline. Nothing lifts or casts a new shadow. A picture inside a linked card may zoom from 1.02 to 1.06 in its frame. All hover rules sit inside `@media (hover: hover) and (pointer: fine)`.
- **Press feedback:** `transform: scale(0.97)` over 100–160 ms on buttons and pressable cards.
- **States:** tabs, accordions and menus 150–250 ms; they close faster than they open (about 120 ms).

## 3. The signature moment (one per marketing page or site)

Reveals show how a page is built, but nobody remembers them. Every marketing page and site, a quiet one included, gets **one moment people remember**. App screens and dashboards don't. It lives on the section where the offer changes something: the story's turn, as named by the story shape (`story.md`), and it uses the client's own content: clay becoming a bowl, a cancelled slot filled from the waitlist, a route drawn across a map.

- **Size.** It changes at least half the screen. A 120 px card moving inside a 1280 px page doesn't count.
- **Length.** It holds 1–3 screens of scrolling, with something new on every screen: one screen for one gesture, about a screen per step.
- **What it is made of.** A line of type, the object itself, or a picture. Never an interface element blown up into a slab.
- **Kinds that hold up** (choose by the content, not by novelty):
  - **Held picture with chapters:** a picture 50–55% of the width stays put while 3–4 short chapters scroll past, and the picture changes with each chapter (a 500 ms crossfade).
  - **Indexed build:** a numbered list of 4–5 steps lights up one step every 0.6 screens while the object beside it gains a layer.
  - **Backdrop statements:** up to five photos, one per screen behind a single short statement.
  - **Camera push:** the hero picture scales in toward its subject (1 to 1.6) and the next chapter appears through the subject's own opening (a door, a screen).
  - **Sheet rises:** the hero picture holds while the next section slides up over it, with a straight top edge.
  - **Object assembles:** a product's parts come together one beat at a time, one word per beat.
  - **Growing line:** a 2 px line drawn by the scroll from the hero to the first real sentence.
- **Everything else stays at the baseline.** At most one more small set piece, in another third of the page, with a plain section between.
- **The hero takes only its entrance** when the page has a signature moment: no loop or tilt in the hero itself.

## 4. Choreography (when several things move together)

1. **Give each element a role:**
   - **Lead:** the thing to notice. It moves first and farthest.
   - **Support:** follows with smaller, shorter motion.
   - **Decoration:** fades only, or nothing.
   - **Still:** everything else, including containers whose content moves.
   - If two things both want to lead, the hierarchy is the problem; motion won't fix it.
2. **Only one thing animates in per container.** If a panel slides in, its content is already there; never also stagger the children.
3. **Vary the stagger.** Use 30–80 ms between items in interfaces (total under 300 ms) and 100–150 ms on marketing pages. Gaps that shrink as the group goes on feel organic; identical gaps feel mechanical. Stagger only the first five or so items.
4. **Order follows importance,** and the direction follows reading order or the cause of the motion.
5. **Run things together by default.** Sequence only when the order means something (cause then effect), or when overlapping would look broken.
6. **Leaving is simultaneous, shorter and simpler.** Leave the way you came; never stagger an exit.
7. **Nothing blocks interaction.** Anything visible can be clicked.

## 5. Values

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* entrances, reveals, press */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* things moving across the screen */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* sheets and drawers */
```

- Entering or exiting: `--ease-out`. Moving on screen: `--ease-in-out`. Color and hover: `ease`. Constant motion (a marquee, progress): `linear`.
- Never use `ease-in` on interface elements, and never animate from `scale(0)`; use 0.95 plus a fade.
- **Springs** (`bounce` 0.1–0.3) only for things the user drags or flicks, and for playful, rare moments.
- Animate `transform`, `opacity` and `clip-path`. Never animate width, height, top, left or margins, and never use `transition: all`.
- Use a blur of 2–4 px to smooth a crossfade between two states that won't blend cleanly (keep it under 20 px).
- Use `font-variant-numeric: tabular-nums` on any number that changes.

## 6. The menu of moves

Each move lists what the content must have and what it must never be used for. If the content doesn't have it, skip the move.

| Move | The content needs | Never for |
|---|---|---|
| Image wipe on scroll (`clip-path: inset(0 0 100% 0)` → `inset(0)`, 700 ms) | One strong photo with a clear subject | Every picture on the page |
| Before/after slider | Two images of the same subject at the same scale | Unrelated pictures |
| Held picture with chapters | 3–4 real steps, each with its own picture | Fewer than three beats |
| Line drawing (an SVG path drawing itself) | A route, a diagram, a signature, a plan | Decoration |
| Thumbnail grows into its detail view | A gallery with real detail | A single image |
| Demo loop inside the product window (3–5 visible changes, 8–12 s, pause button) | One real workflow: start, action, result | Invented features; loops outside a frame |
| Tabs sharing one frame | 2–4 features with a matching picture each | Auto-advancing after someone picks a tab |
| Number counts up once | A real figure from the brief | Invented stats (samples counted up are still samples) |
| Price toggle (monthly/yearly) | Both totals and both periods | Hiding the yearly total |
| Light following the cursor on cards | Material or product cards, desktop only | Text blocks, phones |
| Hold-to-confirm fill (2 s linear, 200 ms snap back) | A destructive action | Ordinary buttons |
| Popover grows from its trigger (`transform-origin` at the trigger) | A menu or popover tied to a button | Dialogs, which stay centred |
| Direction-aware slide (forward goes left, back goes right) | Steps the user moves through | Sibling tabs |

## 7. Leave out (overused, unless the user asks)

- Words lighting up one by one as you scroll (the stock AI trick)
- Rotating or typed-out headline words, typewriter effects
- Fade-up on every section, identical stagger on every group, a parent and its children both animating in
- Bounce or overshoot on interface elements; anything growing from `scale(0)`
- Parallax on everything; backgrounds that loop; glows or blobs that pulse
- Taking over the scroll, or pinning a section longer than about one screen per step
- Logo marquees used as filler; floating icons; floating cards around a device
- Hover that lifts cards or adds shadows; hover motion on touch screens
- Motion on anything keyboard-triggered or used many times a day

## 8. Building it on a Design canvas

How motion shows in each view:
- **On the canvas itself,** CSS animations play once, so only entrances and the first state show.
- **In Play and full-window view,** a page artboard (`expand: "fill"`) scrolls as a real page, and hover, press and controls work.
- **Interactive artboards** need `"is_interactive": true` in `canvas.json`.

Build rules:

- **Where the code goes.**
  - Keep each element's finished look in its inline style.
  - Put motion CSS (keyframes, `:hover`, `:active`, media queries, scroll timelines) in one `<style>` block in `<helmet>`. Use classes prefixed `m-` so viewers can find it.
  - Declare the curves as custom properties there too.
- **Nothing starts hidden.** Each element's own style is its finished state. An entrance puts its starting state only in the keyframe's `from`, so an animation that doesn't run leaves the design complete.
- **Scroll reveals.** Use CSS scroll-driven animation, guarded so nothing breaks where it isn't supported:

  ```css
  @media (prefers-reduced-motion: no-preference) {
    @supports (animation-timeline: view()) {
      .m-reveal { animation: m-rise linear both; animation-timeline: view(); animation-range: entry 0% entry 60%; }
    }
  }
  @keyframes m-rise { from { opacity: 0; transform: translateY(14px); } }
  ```

  The `linear` easing here is right, because the scroll drives the motion.
- **The signature moment.** Build it compact first, and switch to the scroll-held version only in a real scrolling window:
  - **Default view.** Lay out all the beats together as one finished static composition (for example, the chapters beside their pictures in a grid). This is what the canvas, exports, reduced motion and no-script views show.
  - **The upgrade.** In `componentDidMount`, if `document.documentElement.scrollHeight > window.innerHeight * 1.5` and reduced motion is off, set a state flag that switches the section to its held layout. That layout is a tall section, a `position: sticky` stage, and the beats driven by scroll progress.
  - **Scroll progress.** Write it as a CSS custom property on the stage, through a ref, inside one `requestAnimationFrame` per scroll event.
  - **Cleanup.** Listen for changes to `prefers-reduced-motion`, and remove the listeners on unmount.
  - Never build markup from script; only toggle state and set custom properties.
- **Storyboard frames.** Next to a page with a signature moment, add a row of 3–4 small artboards showing the stage at each beat, under a `title1` note naming the moment. Then the moment can be reviewed on the canvas and in a PDF without playing anything.
- **A film of the moment** (for a pitch, say) is a Motion artifact, made only when the user asks.
- **Tweaks.** Offer one `data-props` switch, `motion` (`full` | `baseline` | `off`), so the user can compare.

## 9. Naming the moves

Name every move in the handover in plain words, so the user can give exact feedback. For example: *Motion: hero picture settles while headline lines rise; three sections fade up; held picture with three chapters on "How it's made"; cards tint on hover.*

Common names:
- fade, rise, scale in, pop (with overshoot), reveal (clip or mask)
- stagger, crossfade, morph
- shared-element transition, layout animation, direction-aware slide
- scroll reveal, scroll-driven, parallax, held (pinned) stage
- press feedback, hold to confirm, rubber-banding
- line drawing, number ticker, marquee, idle loop
- ease-out, ease-in-out, spring (stiffness, damping, bounce)

## 10. Motion check (part of step 6)

- **The 50th-view test:** would you want to skip it the 50th time you saw it that day? If so, cut it or make it faster.
- **Marketing pages:** one signature moment, done fully; everything else is the baseline. **App screens:** interaction motion only, nothing on scroll.
- **No screen in the signature moment is empty** or shows two beats overlapping.
- **Words people stop to read never move.**
- **Reduced motion, the canvas view and a PDF export** all show the complete content in reading order.
- **Interruption:** hovering out mid-move, or clicking twice, never jumps or restarts. Use CSS transitions, not keyframes, for anything that can be triggered quickly.
