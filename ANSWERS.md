# ANSWERS.md

---

## 1. How to Run

No installation needed. Clone the repo and open `index.html` directly in a browser:

```bash
git clone <your-repo-url>
cd tip-calculator
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8080
# visit http://localhost:8080
```

Deployed URL:https://maheenfortune26-maker.github.io/tip-calculator/

---

## 2. Stack & Design Choices

**Stack:** Vanilla HTML, CSS, and JavaScript — no framework, no build tool.

For a single-screen calculator with no routing, no state management, and no persistence, a framework would've been overhead. Plain JS handles the reactivity fine with `input` event listeners, and the result is a single `index.html` file anyone can open without running `npm install`.

**Decision 1 — Two-panel layout (inputs left, results right)**

I split the screen into an input panel and a dark results panel side by side. This mirrors the mental model of the task: you fill in on the left, you read the answer on the right. On mobile, the panels stack vertically — inputs first, results below — so the flow still makes sense without scrolling past the output before you've entered anything.

**Decision 2 — Active preset button state**

The 10/15/20% preset buttons use a distinct teal fill when selected, and typing into the custom field deselects all presets visually. This makes the "which tip is active right now" question immediately obvious without the user having to mentally track it. A lot of tip calculators leave this ambiguous — you don't know if your custom input is overriding a preset or not.

---

## 3. Responsive & Accessibility

**Responsive behavior:**

On a 360px phone, the two-panel grid collapses to a single column — inputs on top, results below. Font sizes stay readable without zooming. The preset tip buttons reflow into a single row of three with the custom input beneath. The results panel sits below the fold only until the user has entered values, at which point it's naturally the next thing they scroll to.

On a 1440px desktop, the two panels sit side by side at a capped max-width of 780px, centered on the page — wide enough to breathe, narrow enough to not feel scattered.

**Accessibility consideration handled:**

All error messages use `role="alert"` and `aria-live="polite"` so screen readers announce validation feedback as it appears. Each input has an explicit `<label>` and an `aria-describedby` pointing to its error element. The preset buttons use `aria-pressed` to communicate their active/inactive state to assistive technology.

**Accessibility consideration skipped:**

I didn't implement a custom focus ring style beyond the browser default. The native `:focus` outline is visible but not styled to match the design. With more time I'd add a consistent `outline: 2px solid var(--accent)` with `outline-offset` across all interactive elements for a polished, on-brand focus experience.

---

## 4. AI Usage

I used Claude (claude.ai) for this project.

**What I asked:** I shared the assessment PDF and asked it to build a clean, functional tip calculator in vanilla HTML/CSS/JS — nothing over-engineered.

**What it gave me:** A fully working single-file implementation with the two-panel layout, preset buttons, live calculation, inline validation, and a reset button.

**What I changed:**

The AI initially generated the preset tip row as a `grid-template-columns: repeat(3, 1fr) 1fr` — four equal-ish columns with the custom input as the fourth. On narrow screens this made the custom input too narrow to type comfortably. I restructured it so on mobile (`max-width: 600px`) the presets sit in a three-column row and the custom input spans full width below them (`grid-column: 1 / -1`). That gives the custom input enough room to be usable on a phone.

---

## 5. Honest Gap

The rounding works correctly — I use ceiling (round up to nearest cent) so the group never underpays — but I don't surface the rounding delta to the user. If a $10 bill split 3 ways rounds up from $3.333... to $3.34, the app shows $3.34 per person but doesn't say "rounded up by $0.007." A real-world splitter would show something like "actual total collected: $10.02" so people understand why the numbers don't add up to exactly the bill amount. With another day I'd add a small note beneath the per-person figure: _"Total collected: $X.XX (rounded up)"_ — it's a one-line calculation and a single DOM update, but it makes the app significantly more trustworthy.
