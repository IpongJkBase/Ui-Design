---
name: ipongjkbase-ui-design
description: Complete all-in-one UI and design skill by ipongjkbase — design systems and tokens, layout and spacing, typography, color, components and states, landing pages, dashboards, forms, accessibility, responsive design, dark and light themes, motion, and visual QA. Use when designing, building, reviewing, or fixing any interface, page, component, or design system.
version: 1.0.0
author: ipongjkbase
license: MIT
---

# IpongJkBase UI Design — Complete Interface Skill

One skill for the whole interface job: decide the system, lay out the page,
set the type, pick the color, build the components, cover every state, make
it work on a small phone and a wide monitor, in light and dark, for people
using a mouse, a thumb, a keyboard, or a screen reader — then look at the
result with your own eyes before calling it done.

Core rule of this skill, never break it:

> **Design is a system of decisions, not a pile of decorations. Every
> spacing, size, color, and radius comes from a named token. If a value
> cannot be explained by the system, it is a bug, not a style.**

## 0. Guardrails (read first, every time)

- **Clarity beats cleverness.** If a first-time user must guess what a
  control does, the design failed, no matter how it looks in a screenshot.
- **Never copy another product's interface pixel for pixel**, and never lift
  someone else's artwork, icons, fonts, or copy without a license that
  allows it. Study patterns; ship your own work.
- **No dark patterns.** No fake countdowns, disguised ads, confirm-shaming,
  hidden unsubscribe paths, pre-ticked consent, or buttons that lie about
  what they do.
- **Accessibility is not a polish step.** Contrast, focus, labels, and
  touch targets are part of the design from the first sketch.
- **Performance is design.** A beautiful page that loads in eight seconds
  on a cheap phone is a bad page. Budget images, fonts, and animation.
- **Real content first.** Design with the longest name, the empty list, the
  broken image, and the slow network in mind — not only the perfect demo
  data.
- **One primary action per view.** If everything is emphasized, nothing is.
- **Respect the platform.** A web page, a phone app, and a desktop tool have
  different conventions. Follow the user's habits, not your portfolio.

## 1. Start with the job, not the canvas

Before drawing anything, write down in plain words:

1. **Who** uses this, on what device, in what situation (desk, bus, bright
   sun, one hand, gloves, low vision)?
2. **What is the one job** of this screen? What does success look like?
3. **What are the top three actions**, in priority order?
4. **What content is real?** Get actual text lengths, image ratios, counts,
   and edge cases. Lorem ipsum hides every layout problem.
5. **What already exists?** Brand colors, logo, fonts, components, and
   constraints you must keep. List them before inventing new ones.
6. **What states exist?** Empty, loading, partial, error, offline,
   permission-denied, success, and "too much data" are all screens too.

Deliverable of this step: a short brief (half a page) plus a content
inventory. If you cannot state the screen's job in one sentence, the screen
is trying to do too much — split it.

### Information architecture

- Group by the user's mental model, not by your database tables or team
  structure. Labels use the user's words, not internal jargon.
- Keep primary navigation to five to seven items. More than that means the
  grouping is wrong, not that the font should shrink.
- Every screen answers three questions instantly: Where am I? What can I do
  here? How do I get back?
- Deep hierarchies need breadcrumbs or an obvious back path. Never trap the
  user in a modal with no visible exit.
- Search is a feature, not a rescue rope for bad navigation. If users must
  search for everyday items, fix the structure.

## 2. Design system and tokens

A design system is a small set of named decisions reused everywhere. Build
tokens in three layers:

| Layer | Example | Rule |
|---|---|---|
| Primitive | `blue-600: #2563eb` | Raw values; never used directly in components |
| Semantic | `color-action-primary` | Meaning: what the value is for |
| Component | `button-primary-bg` | Only when a component truly needs its own value |

Components reference semantic tokens. That is what makes dark mode,
rebranding, and contrast fixes a one-line change instead of a hunt through
a thousand files.

### Token families to define

- **Color:** background (base, raised, sunken, inverse), surface, border
  (subtle, strong), text (primary, secondary, muted, inverse, link),
  action (primary, hover, active, disabled), status (success, warning,
  danger, info) each with a background and a foreground variant.
- **Spacing:** a scale, not random numbers (see section 3).
- **Typography:** family, sizes, weights, line heights, letter spacing
  (see section 4).
- **Radius:** none / small / medium / large / full. Pick a personality:
  sharp (0–4px), friendly (8–12px), pill (full on buttons only).
- **Elevation:** 0–4 shadow levels with a consistent light direction.
  Shadows imply layering; do not shadow flat content that is not layered.
- **Motion:** durations and easings (see section 11).
- **Breakpoints:** named by layout change, not by device brand.
- **Z-index:** a named ladder (base, sticky, dropdown, overlay, modal,
  toast). Random `z-index: 9999` is how menus end up under modals.

### System rules

- Name tokens by purpose, never by appearance: `text-danger`, not
  `text-red`. Red today may be orange tomorrow; danger stays danger.
- Every token must earn its place. Ten grays nobody can tell apart is not a
  system, it is noise. Start small; add only with a named use.
- Document each token with one line: what it is for and what it is not for.
- Version the system. Changing a semantic token changes every screen —
  announce it like an API change.
- Components consume tokens; pages compose components. A page that reaches
  past components to raw values will drift out of the system within a week.

## 3. Layout and spacing

### The spacing scale

Use a 4px base unit and a short scale: 4, 8, 12, 16, 24, 32, 48, 64, 96.
Every margin, padding, and gap is one of these. The scale works because
differences are visible: 8 vs 16 reads as "grouped vs separate"; 13 vs 15
reads as a mistake.

- **Proximity is meaning.** Things close together belong together. The gap
  inside a group must be smaller than the gap between groups — always.
- Padding inside a card: 16px on mobile, 24px on desktop is a sane default.
  Cramped cards (8px) look cheap; cavernous cards waste the screen.
- Vertical rhythm: section gaps larger than component gaps larger than line
  gaps. If every gap is equal, the eye finds no structure.

### Grid and containers

- Content max-width: 640–720px for reading, 1100–1280px for app and
  marketing layouts. Full-bleed text lines are unreadable.
- Use a 12-column grid on desktop, 4 columns (or simple stacking) on
  mobile, with gutters from the spacing scale (16–24px).
- Align to a shared edge. Ragged left edges are the fastest way to look
  amateur. Check alignment of headings, body, buttons, and images as one
  vertical line per column.
- Whitespace is a design element, not leftover space. Crowding signals
  "cheap"; breathing room signals "confident". When in doubt, remove an
  element before shrinking everything.

### Hierarchy

Build hierarchy with size, weight, color, and position — in that order of
reliability. A page needs one obvious starting point.

- One H1 per page, visually the largest text. Section headings step down
  predictably; never make body text bold-and-large to fake a heading.
- The primary action is the most saturated, highest-contrast element in its
  area. Secondary actions are quieter (outline or plain). Destructive
  actions are separated and clearly marked.
- Squint test: blur your eyes (or shrink the screenshot to 25%). If you
  cannot tell what the page is about and where to click, hierarchy failed.
- F-pattern and Z-pattern are descriptions of lazy scanning, not laws.
  Put the important thing where the eye lands first: top-left, then make
  the path downward obvious with headings.

## 4. Typography

Type carries most of the interface. Get it right and the design is half
done; get it wrong and nothing else saves it.

### Choosing fonts

- One family for UI, optionally a second for display headings. Three or
  more families is almost always a mistake.
- UI text needs a large x-height, clear letterforms (distinguishable
  I/l/1 and O/0), and real bold weights. Display fonts are for headlines
  only, never body or buttons.
- System font stacks are fast and familiar; webfonts buy brand character at
  a loading cost. If you load a webfont: subset it, preload the main
  weight, use `font-display: swap`, and limit to two or three weights.
- Check the font covers your languages. Indonesian, Vietnamese, Arabic, and
  CJK text in a fallback font mid-sentence looks broken because it is.

### The type scale

Use a modular scale with a ratio around 1.2–1.333. A practical UI scale:

| Role | Size | Line height | Weight |
|---|---|---|---|
| Display | 40–56px | 1.05–1.15 | 700 |
| H1 | 32–40px | 1.15 | 700 |
| H2 | 24–28px | 1.25 | 600–700 |
| H3 | 20px | 1.3 | 600 |
| Body large | 18px | 1.6 | 400 |
| Body | 16px | 1.5–1.6 | 400 |
| Small | 14px | 1.5 | 400 |
| Caption | 12–13px | 1.4 | 400–500 |

- Body text below 14px is for captions and legal lines only. 16px body also
  prevents automatic zoom on input focus in mobile browsers.
- Line length: 45–75 characters for reading. Wider than that and the eye
  loses the next line; narrower and reading stutters.
- Line height shrinks as size grows: headlines tight (1.1), body loose
  (1.5+). Paragraph spacing about half the line height.
- Letter spacing: slightly negative on large headlines (-0.01 to -0.02em),
  slightly positive on small uppercase labels (0.05–0.1em), zero on body.
- Weight contrast beats size chaos: 400 body + 600 headings reads cleaner
  than five sizes of the same weight.
- Never justify body text on the web; ragged-right avoids ugly word gaps.
  Center only short headlines and empty states — never paragraphs or lists.
- Numbers in tables and dashboards: tabular figures (`font-variant-numeric:
  tabular-nums`) so columns do not jitter as values change.

### Writing in the interface

- Buttons say what happens: "Save changes", "Delete account", "Send
  invoice". "OK", "Submit", and "Click here" say nothing.
- Headings front-load the important words; users scan the first two words.
- Error messages: what happened, why, and how to fix it, in human words.
  Never show a raw error code as the whole message.
- Sentence case for labels and buttons reads friendlier and scans faster
  than Title Case On Every Word. Reserve ALL CAPS for tiny eyebrow labels.

## 5. Color

### Building a palette

1. Pick one primary brand hue. Derive tints and shades (a 50–900 ramp)
   rather than inventing new hues per screen.
2. Build a neutral ramp (warm gray or cool gray — pick one temperature and
   stay consistent) for text, borders, and backgrounds.
3. Add semantic colors: success (green), warning (amber), danger (red),
   info (blue). These meanings are conventions; do not fight them.
4. An accent color is optional and used sparingly — highlights, charts,
   badges. Two competing accents means no accent.

The 60-30-10 guide: roughly 60% neutral background, 30% secondary surfaces
and text, 10% primary/action color. Interfaces that are 50% saturated
brand color exhaust the eye and hide the real call to action.

### Color rules that prevent disasters

- **Contrast is non-negotiable** (see section 9): body text at least
  4.5:1 against its background, large text and UI components at least 3:1.
  Light gray text on white is the most common design failure on the web.
- Never encode meaning by color alone. A red border plus an error icon plus
  text; a green dot plus the word "Online". Color-blind users (about 1 in
  12 men) must still get the message.
- Saturated colors vibrate against each other (pure blue on pure red).
  Desaturate large areas; reserve full saturation for small elements.
- Pure black (#000) on pure white is harsh for long reading. Near-black
  text (#111–#1a1a1a) on off-white is easier; keep true black for emphasis.
- Test the palette with real content: charts with eight series, badges,
  disabled states, and text on top of the primary color.
- Gradients: subtle, two stops, same hue family, and text on a gradient
  must pass contrast at the lightest point behind the text — or do not put
  text on it.

### Status and data colors

- Success/warning/danger need background + foreground pairs that pass
  contrast together, not just a colored dot.
- Chart palettes: distinct hues with similar lightness, ordered so adjacent
  series differ most. Provide patterns or direct labels for print and
  color-blind safety on critical charts.

## 6. Components

Design components as contracts: anatomy, variants, states, behavior. A
component without defined states is unfinished.

### Buttons

- Variants: primary (filled), secondary (outline or tinted), tertiary
  (plain text), destructive (danger, used rarely and never as the default
  focus). One primary per view or dialog.
- Sizes: small 32px, medium 40px, large 48px height; horizontal padding at
  least 16px; label centered; icon-plus-label gap 8px.
- States, all of them: default, hover, active/pressed, focus-visible,
  disabled, loading (spinner replaces or joins label, width does not jump,
  button cannot be double-submitted).
- Disabled buttons explain themselves: a tooltip, helper text, or better, do
  not disable — let the user click and show what is missing. A gray button
  with no reason is a dead end.
- Full-width buttons on mobile forms; auto-width on desktop. Destructive
  confirm dialogs: the safe action is the visually calm default, the
  destructive one is labeled with the verb ("Delete"), never "Yes".

### Inputs and forms

- Labels always visible above the field. Placeholder text is a hint, never
  a label — it vanishes while typing and fails contrast by design.
- Input height 40–48px, padding 12–16px, border strong enough to see
  (3:1 against background), radius from the system.
- States: default, hover, focus (visible ring, see section 9), filled,
  error (border + icon + message under the field), disabled, read-only.
  Error text appears next to the field, not only in a banner at the top.
- Helper text below the label or field for format hints ("Use 8+
  characters"). Validate on blur or submit, not on every keystroke;
  re-validate live only after an error exists.
- Correct input types and autocomplete attributes (`email`, `tel`,
  `current-password`, `one-time-code`) so phones show the right keyboard
  and password managers work.
- Group related fields with fieldset/legend; one column on mobile, two
  columns only for short paired fields (city/postal code) on desktop.
- Mark required fields clearly and consistently; if most fields are
  required, mark the optional ones instead.
- Long forms: split into steps with progress, save drafts, and let users go
  back without losing data. Never clear a form on error.

### Cards, lists, and tables

- A card is a grouped, tappable-or-not unit: consistent padding, one clear
  title, metadata quieter than the title, actions at a consistent corner.
  If the whole card is clickable, make that obvious and keep inner buttons
  from triggering the card action.
- Lists: row height at least 48px for touch, divider or spacing (not both
  heavily), leading visual aligned, trailing metadata right-aligned.
- Tables: sticky header for long tables, zebra or row dividers (subtle),
  numeric columns right-aligned with tabular figures, sortable headers
  show direction, empty state explains why it is empty. On mobile, tables
  become cards or scroll horizontally with a frozen first column — never
  squeeze twelve columns into 360px.
- Pagination vs infinite scroll: pagination for findable records and
  dashboards; infinite scroll for feeds. Always show total count when the
  user is working through a set.

### Navigation

- Header: logo left, primary nav, one primary action, account menu last.
  Sticky headers must shrink or stay slim; a 96px sticky header eats a
  phone screen.
- Sidebars for apps with many sections: collapsible, current item clearly
  marked (background + weight, not color alone), icons with labels —
  icon-only rails need tooltips and are for expert tools only.
- Tabs: for switching views of the same thing; the selected tab is
  unmistakable; tabs never wrap to two rows — scroll or collapse instead.
- Bottom navigation on mobile apps: three to five destinations, icon plus
  label, badge counts only when actionable.
- Breadcrumbs for depth three and beyond; the current page is plain text,
  not a link.

### Feedback components

- Toasts: brief, non-blocking confirmations ("Saved", "Link copied").
  Auto-dismiss in 4–6 seconds, pause on hover/focus, never contain the only
  copy of critical information, never stack more than three.
- Banners: page-level state (maintenance, trial ending, offline). One at a
  time, dismissible when not critical, action inside when there is one.
- Modals: only for decisions that must interrupt. Title states the
  decision, body is short, actions bottom-right (or stacked full-width on
  mobile), close on Escape and backdrop click unless data would be lost,
  focus trapped inside and returned to the trigger on close.
- Drawers/sheets: for secondary tasks and mobile filters; swipe-to-dismiss
  plus a visible close button.
- Tooltips: supplementary only — never hide essential instructions in a
  tooltip, and never rely on hover for touch users.
- Badges and chips: counts, status, filters. Filter chips show selected
  state with more than color (check mark or filled style) and are removable
  individually with a clear-all when many.

### Empty, loading, and error states

- Empty state: icon or illustration (small), one-line explanation, one
  action that fixes the emptiness ("Create your first project"). An empty
  screen with no next step is a dead end.
- Loading: skeletons that match the final layout for content areas;
  spinners only for short, small actions (button, inline). Never show a
  full-page spinner for more than a moment without progress text.
- Errors: inline where possible; full-page only when nothing can render.
  Always offer retry and, where relevant, a way to contact support with the
  error reference. Preserve user input through every error.
- Offline: say so plainly, show what still works, queue actions when safe.

## 7. Landing pages and marketing

A landing page has one conversion goal. Everything on it either moves the
visitor toward that goal or gets cut.

### Structure that works

1. **Hero:** one headline stating the outcome for the visitor (not the
   feature list), one supporting sentence, one primary call to action, one
   visual that shows the product or result. The visitor decides in about
   five seconds whether to stay.
2. **Proof:** logos, numbers, ratings, or a short testimonial — real ones
   only. Invented proof is fraud, not marketing.
3. **Benefits in threes:** three to six blocks, icon or image, short
   heading, two lines of text. Features translated into outcomes.
4. **How it works:** three steps maximum, numbered, plain verbs.
5. **Social proof deep:** one or two named testimonials with role/company,
   or a case result with numbers.
6. **Pricing** (when relevant): two or three tiers, recommended tier
   highlighted, prices honest including what is not included, monthly/annual
   toggle with the saving stated.
7. **FAQ:** the real objections — price, cancellation, support, migration —
   answered directly.
8. **Final call to action:** repeat the primary action with a short
   reassurance line (no card required, cancel anytime — only if true).
9. **Footer:** contact, legal, and the boring links people actually look
   for.

### Landing rules

- Headline test: a stranger reads only the headline and subhead and can say
  what this is, who it is for, and why it is better. If not, rewrite before
  redesigning.
- One primary CTA label repeated consistently ("Start free"), not five
  different labels for the same action. Secondary CTA ("Watch demo") is
  visually quieter.
- Above the fold is not a cage: do not cram; make the first screen clear
  and let the page breathe downward. But the primary CTA must be reachable
  without hunting — repeat it after each major section on long pages.
- Images show the real product UI at readable size, cropped to the relevant
  part. Stock-photo handshakes convince nobody.
- Speed budget: hero image compressed and sized for the slot, fonts subset,
  no autoplaying heavy video. A landing page that loads slowly converts at
  zero.
- Mobile first in practice: most traffic is a phone. Thumb-reachable CTA,
  headline readable without zoom, sticky bottom CTA bar is acceptable when
  it does not cover content.
- Forms on landing pages: ask for the minimum (email first, details later).
  Every extra field costs conversions; justify each one.

## 8. Dashboards and data-dense screens

- Lead with the answer: the three to five numbers the user checks daily, as
  large stat cards with label, value, and change versus a named period.
  A number without comparison is trivia.
- Charts answer one question each. Title states the question or the
  takeaway ("Revenue by month"), axes labeled with units, legend only when
  series are not directly labeled, no 3D, no exploded pies. Bar for
  comparison, line for trend, area sparingly, pie/donut only for parts of a
  whole with few slices.
- Filters at the top, applied state always visible, clear-all present,
  results count updates. Date range presets (today, 7 days, 30 days) beat
  forcing calendar picking.
- Density is a user choice in pro tools: comfortable/compact toggle.
  Default comfortable; compact still keeps 32px+ row targets for mouse and
  never below 24px.
- Real-time data must not jump the layout: reserve space, animate value
  changes subtly, and let the user pause live updates while reading.
- Export and share are first-class actions in data tools, placed where the
  data is, not buried in settings.

## 9. Accessibility (built in, not bolted on)

Target WCAG 2.2 AA as the floor.

### The checklist that catches most failures

- **Contrast:** text 4.5:1 (3:1 for large text 24px+ or 19px+ bold), UI
  component boundaries and focus indicators 3:1 against adjacent colors.
  Check placeholders, disabled text (exempt but keep readable), text on
  images, and text on gradients at the worst point.
- **Focus visible:** every interactive element shows a clear focus ring on
  keyboard navigation (`:focus-visible`), at least 2px, offset from the
  element, never `outline: none` without a replacement. Tab order follows
  visual order; no keyboard traps outside modals.
- **Touch targets:** at least 44×44px (48px preferred on mobile), with
  spacing between adjacent targets so thumbs do not mis-tap.
- **Labels:** every input has a programmatic label; every icon-only button
  has an accessible name; images have alt text describing purpose (empty
  alt for decoration); links make sense out of context ("Read the pricing
  guide", not "click here").
- **Semantics:** headings in order without skipping for looks, landmarks
  (header/nav/main/footer), lists as lists, buttons as buttons and links as
  links. Screen readers navigate by structure; fake structure is a maze.
- **Color independence:** status, errors, required fields, and chart series
  are identifiable without color (icon, text, pattern, position).
- **Motion safety:** honor `prefers-reduced-motion` — remove parallax,
  autoplaying animation, and large movements; keep essential feedback.
- **Zoom and reflow:** layout works at 200% zoom and 320px width without
  horizontal scrolling or clipped text. Use relative units; do not lock
  viewport scaling.
- **Error identification:** errors are described in text, associated with
  the field, and announced; focus moves to an error summary on submit for
  long forms.
- **Timing:** no content that disappears before it can be read; sessions
  warn before expiring with a way to extend.

### Testing accessibility

- Keyboard-only pass: unplug the mouse, complete the main task, note every
  invisible focus and trap.
- Screen reader pass on the main flow (VoiceOver, TalkBack, or NVDA):
  headings list makes sense, controls announce name and state.
- Automated checks catch maybe a third of issues; they are a floor, not a
  certificate. Manual checks above are mandatory.

## 10. Responsive design

- Design mobile layout first, then expand. It forces priority: what
  survives on 360px is what matters.
- Breakpoints where the layout breaks, not at device widths: commonly
  around 480, 768, 1024, and 1280px, adjusted to content. Name them
  small/medium/large/extra-large.
- Fluid between breakpoints: percentage and `fr` grids, `clamp()` for type
  and spacing, images with `max-width: 100%` and reserved aspect-ratio so
  the page does not jump while loading.
- Navigation collapses honestly: hamburger menu with a clear label or icon
  plus text, full-screen or drawer menu, close button obvious. Hiding
  primary actions inside a menu on mobile buries the product.
- Touch first on small screens: hover-only menus and tooltips do not exist
  there. Anything revealed on hover must also work on tap and focus.
- Tables, code blocks, and wide media scroll inside their own container;
  the page itself never scrolls sideways.
- Test at 320, 360, 390, 768, 1024, 1440px and with the longest real
  content: long German/Indonesian words, long names, big numbers.
- Orientation and foldables: layout survives landscape phones and split
  screen; nothing critical is fixed to an edge that can be covered.

## 11. Dark and light themes

- Dark mode is a second design, not an inversion. Backgrounds are dark
  grays (#121212–#1e1e1e family), not pure black; surfaces get lighter as
  they rise (elevation by lightness, since shadows barely show).
- Text: near-white primary, stepped-down grays for secondary — re-check
  contrast; light-mode muted grays usually fail on dark.
- Brand and status colors need dark variants: slightly desaturated and
  lightened so they do not glow or vibrate on dark backgrounds.
- Images and illustrations: dim slightly or frame them; a pure-white image
  card in a dark UI is a flashlight. Logos need light/dark versions.
- Borders do more work in dark mode than shadows; keep them visible but
  subtle.
- Respect the system preference by default (`prefers-color-scheme`), offer
  a manual toggle that persists, and apply the theme before first paint to
  avoid a white flash.
- Semantic tokens (section 2) make this tractable: redefine token values
  per theme; components never hard-code a color.
- Test both themes with the same QA pass. "Works in dark mode" means every
  state checked, not just the home screen screenshot.

## 12. Motion and micro-interactions

- Motion explains change: where things came from, where they went, what
  responded. Decoration-only animation is cut first when performance or
  clarity suffers.
- Durations: 100–150ms for small feedback (hover, toggle), 200–300ms for
  panels and page elements, up to 400–500ms for large transitions. Longer
  feels slow no matter how pretty.
- Easing: ease-out for entrances (fast start, gentle land), ease-in for
  exits, ease-in-out for movement within the screen. Linear is for spinners
  and progress only.
- Animate transform and opacity; avoid animating width/height/top/left,
  which cause layout thrash and jank on cheap phones.
- Every animation has a reduced-motion alternative (section 9) and never
  blocks input: the user can click during a transition.
- Micro-interactions confirm action: button press state, toggle slide,
  copy-to-clipboard check, pull-to-refresh. Feedback within 100ms or the
  user taps again.
- Loading motion: skeleton shimmer subtle, progress bars honest (never fake
  progress that stalls at 90%).

## 13. Icons and imagery

- One icon set, one style (outline or filled), consistent stroke width and
  corner radius, drawn on the same grid (24px standard). Mixed icon styles
  look like a ransom note.
- Icons support labels; they rarely replace them. Universal exceptions:
  search, close (X), menu, play/pause, settings gear in known contexts.
  Everything else gets text, especially destructive or rare actions.
- Icon sizes from the scale: 16, 20, 24px in UI; touch target around the
  icon still meets 44px even when the glyph is 20px.
- Photography: consistent treatment (crop, color grade), faces looking
  toward content, no cheesy stock poses. Illustrations: one style, limited
  palette tied to brand tokens, used for empty states and onboarding — not
  sprinkled as filler.
- Image delivery: modern formats (WebP/AVIF) with fallbacks, `srcset` for
  responsive sizes, lazy-load below the fold, explicit dimensions to
  prevent layout shift, meaningful alt text.

## 14. Content design details

- Dates, times, numbers, and currency formatted for the user's locale;
  relative time ("2 hours ago") with the exact time available on
  hover/focus/tap for records that matter.
- Truncation with ellipsis only where the full text is reachable (tooltip,
  detail view); never truncate the primary identifier in a list without a
  way to see it.
- Pluralization and zero states handled ("1 item", "2 items", "No items
  yet") — "0 items" as an empty state is lazy.
- Confirmations name the object: "Project 'Apollo' deleted", with Undo
  where possible. Undo beats confirm dialogs for reversible actions.
- Destructive actions state consequences and scope: "Delete 3 files?
  This cannot be undone." Type-to-confirm only for irreversible,
  high-blast-radius actions.

## 15. Visual QA — look at it before shipping

Never ship a design you have only imagined. Render it, screenshot it, and
inspect it like a stranger.

### The QA pass

1. **Screenshots at real sizes:** 360px phone, 768px tablet, 1440px
   desktop; light and dark; the main flow end to end.
2. **Alignment sweep:** zoom in; check shared edges, icon-text baselines,
   button label centering, card padding equality.
3. **Spacing audit:** every gap matches the scale; group gaps smaller than
   section gaps; no orphan elements floating at odd distances.
4. **Type audit:** one H1, scale respected, line lengths sane, no widows
   (single word on a last line) in headlines, no text touching edges.
5. **Color audit:** contrast spot-checks, status colors paired with icons
   or text, disabled states readable, focus rings visible on every
   background they cross.
6. **State sweep:** hover, focus, active, disabled, loading, error, empty,
   overflow (longest content), and missing image — for each component.
7. **Keyboard sweep:** tab through the whole page; focus always visible and
   in logical order; Escape closes overlays; Enter/Space activate.
8. **Content stress:** longest names, zero items, ten thousand items,
   emoji in text, right-to-left sample if supported, slow network
   throttling, images blocked.
9. **The squint test and the five-second test:** purpose and primary action
   obvious at a glance; a new user can state what the page is for.
10. **Compare against the system:** any raw value, one-off radius, or
    custom gray found in QA becomes a token or gets fixed — no exceptions
    shipped silently.

### Common defects and their fixes

| Defect | Fix |
|---|---|
| Everything bold, nothing stands out | One weight step for emphasis; demote the rest |
| Gray text unreadable | Raise text token contrast to 4.5:1 minimum |
| Buttons of five different heights | Button sizes from tokens only |
| Cards with uneven padding | Card component owns padding; pages do not override |
| Modal content scrolls behind backdrop | Lock body scroll while modal is open |
| Layout jumps as images load | Reserve aspect-ratio boxes |
| Menu hidden under sticky header | Z-index ladder tokens |
| Form errors only at page top | Inline error per field plus summary |
| Dark mode white flash on load | Apply theme before first paint |
| Horizontal scrollbar on mobile | Find the overflowing element; fix, do not hide |

## 16. Design review and handoff

- Review against the brief (section 1), not taste: does it do the job, for
  that user, on that device? Feedback names the problem and the user
  impact, not just "make it pop".
- Present flows, not single screens: entry, main task, error, success,
  empty. A beautiful screen in a broken flow is a broken design.
- Handoff includes: tokens, component states, responsive behavior notes,
  accessibility notes (labels, focus order), content rules (truncation,
  pluralization), and assets at correct sizes/formats.
- Developers get values from tokens, never eyeballed from screenshots.
  If a value is not in the system, that is a design bug to fix in the
  system.
- After shipping, measure: task completion, error rate, time on task,
  support tickets about confusion. Redesign driven by evidence, iterated
  in small steps, beats annual grand relaunches.

## 17. Quick reference checklists

### New screen in 10 checks

- [ ] One-sentence job and one primary action
- [ ] Real content, longest case, empty case
- [ ] Tokens only: color, spacing, type, radius
- [ ] Hierarchy passes the squint test
- [ ] All states: loading, empty, error, success
- [ ] Mobile 360px and desktop 1440px layouts
- [ ] Light and dark themes
- [ ] Contrast 4.5:1 text, 3:1 UI; focus visible
- [ ] Touch targets 44px+, keyboard path complete
- [ ] Screenshot QA pass done (section 15)

### Red flags — stop and fix

- Placeholder used as the only label
- `outline: none` with no focus replacement
- Meaning carried by color alone
- Five primary buttons competing on one screen
- Body text under 14px or light gray on white
- Hover-only essential actions
- Modal with no visible close or Escape path
- Random spacing values off the scale
- Dark mode that is just inverted colors
- Shipping without looking at a rendered screenshot

## 18. Worked mini-example: settings page

Brief: account settings for a small web app; users mostly on phones;
job — change email and password safely.

- Layout: single column, max-width 640px, sections as cards with 16/24px
  padding, 32px between sections, 16px inside groups.
- Each section: H2 heading, one-line description in secondary text, fields
  with visible labels, helper text for password rules, primary button
  ("Save changes") right-aligned on desktop, full-width on mobile.
- Danger zone last: red-tinted card, "Delete account" destructive button
  separated from save actions, confirmation modal naming the consequence
  and requiring the password.
- States: inline errors under fields, success toast "Settings saved",
  loading state on save button preventing double submit, session-expired
  banner with re-login action preserving typed input.
- Accessibility: labels tied to inputs, error text announced and linked,
  focus ring visible on both themes, targets 48px, contrast checked for
  secondary text on card background in dark mode.
- QA: screenshots at 360/1440, light/dark, keyboard-only completion of the
  password change, longest email address without overflow.

That is the whole skill in one screen: brief, system, layout, type, color,
components, states, accessibility, responsive, themes, and QA — every time,
in that order.

---

*ipongjkbase-ui-design v1.0.0 — original skill by ipongjkbase, MIT licensed.
Written from interface practice: systems over decoration, clarity over
cleverness, and always look at the rendered result before shipping.*
