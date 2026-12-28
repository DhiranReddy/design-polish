---
name: "design-polish"
description: "Final polish pass on a website or web UI before publishing: 33 checks with fixes. Use for \"polish this\", \"looks vibe-coded\", \"make it look less AI\", or pre-launch review of any page or component."
---

# Design polish

A last pass that removes the small faults that make a generated UI look unfinished. It refines an existing design. It does not redesign one: keep the layout, copy meaning and brand unless a check below requires a change.

## Workflow

1. **Find the design system first.** Look for tokens, a Tailwind theme, CSS variables and shared components. Every fix should reuse them. If there are none, derive a small set from the values already used most, rather than inventing a new look.
2. **Look at the page rendered**, not only the code. If a browser is available, take screenshots at 320, 390, 768 and 1440 px wide. Several of these faults (stray edges, wrapped labels, sideways scroll) are hard to see in source. If you cannot render it, say so and mark visual checks as unverified.
3. **Run all 33 checks.** Mark each one fixed, already fine, not applicable, or unverified.
4. **Fix at the shared source.** One wrong button style belongs in the button component, not in ten pages.
5. **Re-check** the same widths, tab through the page with a keyboard, and confirm nothing regressed.
6. **Report** in the format at the end.

If the user asked only for a review, report the findings and change nothing.

## The checks

### Layout

**1. Few alignment lines.** Count the distinct left edges in each section. Icons, headings, body text and buttons should share as few as possible, because one stray edge reads as a mistake. Remove one-off margins and use a shared grid or padding token.

**2. Button labels stay on one line.** Use `white-space: nowrap`, but nowrap alone can push a long label out of its container. Shorten the label first, then let the button group stack on narrow screens. Test at 320 px and with the longest translation, if the site has any.

**3. Highlights extend past the text.** The active or hovered row's background should stick out beyond the label, while the label stays aligned with its neighbours. Give every row the same inline padding and offset it with an equal negative margin. Never add padding only to the active row, since that makes its text jump.

```css
.nav-item { padding-inline: 12px; margin-inline: -12px; border-radius: 8px; }
.nav-item[aria-current="page"] { background: var(--surface-active); }
```

**4. Nothing scrolls sideways.** Find the element that overflows and fix that. Usual causes: long URLs, fixed widths, `100vw`, wide tables, and flex or grid children missing `min-width: 0`. Do not hide the symptom with `overflow-x: hidden` on the body: it cuts off content and can break sticky positioning. Wide tables and code blocks may scroll inside their own container.

```css
.prose { overflow-wrap: anywhere; }
.flex-child { min-width: 0; }
```

To locate the culprit, run this in the page:

```js
[...document.querySelectorAll('*')].filter(e => e.getBoundingClientRect().right > document.documentElement.clientWidth + 1)
```

**5. Full-height screens use `svh`.** It is sized for the visible area with the browser bars showing, so the layout does not move when they hide. Keep a fallback, and use `min-height` so tall content can grow.

```css
.hero { min-height: 100vh; min-height: 100svh; }
```

### Color and depth

**6. Neutrals share one hue.** Mixing cool grays with a warm background is a common giveaway of generated UI. Pick one hue for backgrounds, borders, muted text and shadows, and vary only lightness and a little chroma. This applies to neutrals, not to accent or status colors. Lighter and darker steps of an accent follow the same rule: keep the hue and change lightness. In charts, use such steps only for ordered data, because unrelated categories need colors people can tell apart. Build the steps in OKLCH rather than HSL: at the same HSL lightness, yellow looks far brighter than blue, so a set that matches on paper looks uneven.

```css
:root { --h: 75; --bg: oklch(98% .008 var(--h)); --border: oklch(89% .012 var(--h)); --muted: oklch(48% .015 var(--h)); }
```

**7. Gradients are eased.** A two-stop fade leaves a visible line where it ends. Add in-between stops that follow a curve, especially for fades over photos. Then check that text on top still has enough contrast.

```css
.fade { background: linear-gradient(to top, rgb(0 0 0 / .8), rgb(0 0 0 / .675) 25%, rgb(0 0 0 / .4) 50%, rgb(0 0 0 / .125) 75%, rgb(0 0 0 / 0)); }
```

**8. Shadows on color are tinted.** Gray or black shadows look dirty on a colored background. Use a darker shade of that background's hue at low opacity. Everywhere, two soft layers look more real than one heavy one: a small close shadow for contact and a wide faint one for height.

```css
.card { box-shadow: 0 1px 2px rgb(0 0 0 / .06), 0 8px 24px rgb(0 0 0 / .08); }
```

**9. The project's design system wins.** Replace stock greens, reds and blues with the project's own tokens. Keep the meaning (success, warning, error) and change only the shade. If a needed token is missing, add it to the system instead of hardcoding it.

### Type

**10. No thin weights on small text.** Below about 18 px use weight 400 or more. Thin strokes disappear on low-density screens and over images. Check contrast too: 4.5:1 for normal text.

**11. Slashed zeros in codes.** For access codes, IDs, keys and code, so 0 and O cannot be confused. It only works if the font includes the feature, so confirm it visually, and switch to a mono font that has it if not.

```css
.code { font-variant-numeric: slashed-zero tabular-nums; }
```

**12. Quote marks hang outside the text.** In pull quotes, the first letter should line up with the lines below it. `hanging-punctuation` has limited browser support, so use a negative indent and tune it to the font.

```css
.pull-quote { text-indent: -0.45em; }
```

Make sure the mark is not clipped at the screen edge on mobile.

### Motion

**13. Animation stays smooth.** Treat 24 fps as the point of failure, not the target. Aim for 60. Animate `transform` and `opacity` instead of `width`, `height`, `top` or `box-shadow`. Check with CPU throttling when possible, and respect `prefers-reduced-motion`.

**14. Overlapping items fade as one group.** For avatar stacks and layered cards, put the opacity on the parent. Fading each child separately shows the overlaps through one another.

### Accessibility

**15. Focus ring stays.** Never ship `outline: none` without a clear replacement. Keyboard users lose their place without it.

```css
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

**16. Urgency is stated in words.** Color alone fails for color-blind users. Pair it with text, and an icon or action when useful: "Past due" with a "Pay now" button, not just a red date. Use only states the data supports; do not invent urgency.

### Sharing

**17. Meta tags and a preview image.** Search results and group chats show these before anyone sees the page. Replace framework defaults such as "Create Next App". Set a title, description, favicon, canonical URL, `og:title`, `og:description`, `og:image` and `twitter:card`. Use an absolute URL for the image, about 1200 x 630 px, and confirm it loads. Use the framework's own metadata API if it has one. Ask for the live domain if it is unknown rather than guessing it.

### Text and spacing

**18. Long text is left-aligned and regular weight.** Centring suits a heading and a line or two below it. From about three lines, readers lose the start of each line. Keep body text at regular weight, so that bold still means something. In right-to-left languages, align to the start instead, which `text-align: start` handles.

**19. Headlines are set tighter than body text.** Large type at body line height looks loose. Use about 1.1 for big headlines and about 1.5 for body. Check two-line headings in any language with accents or tall letters, so lines do not touch.

**20. Space shows what belongs together.** Put clearly more space above a heading than below it, about twice as much, so it attaches to its own text. For a big number with a small caption, a gap close to the caption's text height is a good start.

**21. Buttons and pills have room at the sides.** Horizontal padding is about twice the vertical, and the label takes up about half the button's height. The main button on a landing page can be larger than those inside the app, around 48 to 56 px high.

**22. Mixed sizes share a baseline, and amounts line up.** A price and its "/ month" sit on one line, not centred against each other. In tables, right-align amounts with the same number of decimals, and right-align their column heading too.

```css
h1 { line-height: 1.1; }
h2 { margin-block: 2em .75em; }
.button { padding: 12px 24px; line-height: 1.5; }
.price { display: flex; align-items: baseline; gap: .25em; }
td.amount, th.amount { text-align: end; font-variant-numeric: tabular-nums; }
```

### Color in context

**23. Text on a colored panel takes the panel's hue.** On a pale yellow notice, very dark brown looks calmer than black. Keep at least 4.5:1 contrast. Gray text on color is the common mistake: it looks faded and often fails.

**24. Dark mode has its own colors.** Fully saturated colors glare on dark backgrounds. Lower the saturation, adjust lightness, and prefer a tinted panel with colored text to a solid bright block. Check contrast again, because light-mode pairs do not carry over. Show height with lightness: the page is darkest, cards are a step lighter, and pop-ups are lightest, because shadows hardly show on black. Three clear steps are enough, and a card must never be darker than the page behind it.

```css
[data-theme="dark"] { --page: oklch(15% .01 var(--h)); --card: oklch(21% .012 var(--h)); --popup: oklch(27% .014 var(--h)); }
```

### Forms and actions

**25. Every field has a visible label.** Placeholders vanish when typing starts, so people cannot check what they entered. Use a real `<label>` above the field, and keep the placeholder for an example, if one helps.

**26. Buttons say what happens.** "Pay $48.00" beats "Submit". Use sentence case throughout, unless the brand has a written rule. Keep Delete well away from Save, give it a quieter style, and offer Undo or ask first.

**27. Empty screens give a next step.** Say what will appear here and offer one button that starts it. "No results" after a search is a different case: offer to clear the filters.

### Surfaces and images

**28. Nested corners share a centre.** Inner radius = outer radius minus the gap between them. The same radius on both makes the gap thicker at the corners. If the gap is larger than the outer radius, use a small or square inner corner.

**29. Borders on mixed backgrounds are see-through.** A solid gray line looks pasted on over color or a photo. Use a low-opacity dark line on pale surfaces, and a light one in dark mode and on strong colors, where a dark line vanishes. This is for decoration. The outline of an input or a checkbox still needs 3:1 contrast, so give it a stronger color.

**30. Gradients between two hues stay clean.** Blue to orange turns gray in the middle, because the browser mixes them in sRGB. Adding `in oklch` keeps the color strong, but it travels through other hues, such as pink. If those do not belong to the brand, use `in oklab`, which is calmer, or choose a middle color yourself. Check text contrast along the whole width.

**31. Icons match the weight of their label.** Compare the icon's line with the stems of the letters beside it. Regular text usually wants about 1.5 px at 20 px size, and semibold about 2 px. Use one icon family, because mixing them is where this usually breaks.

**32. Scrolling rows fade at the edge.** A mask works on any background, unlike a painted gradient. It fades everything on the element, so put the background color on the parent. Pad the row by the width of the fade, so the first and last items are clear when the row reaches its ends. A fade only hints that there is more, so keep the row reachable by keyboard.

**33. Product photos lose their white box.** On a light panel, `mix-blend-mode: multiply` hides a white background. It also tints the product slightly and turns it almost black on a dark panel, so switch it off there and keep a light tile behind the photo. Where the exact color matters, use a cut-out image instead.

```css
.card { --r: 20px; --gap: 8px; border-radius: var(--r); padding: var(--gap); border: 1px solid var(--hairline); }
.card > img { border-radius: max(0px, calc(var(--r) - var(--gap))); }
:root { --hairline: rgb(0 0 0 / .12); }
[data-theme="dark"] { --hairline: rgb(255 255 255 / .14); }

.warm { background: linear-gradient(90deg, #2563eb, #f59e0b); background: linear-gradient(90deg in oklch, #2563eb, #f59e0b); }

.row { --fade: 32px; overflow-x: auto; padding-inline: var(--fade); scroll-padding-inline: var(--fade); mask-image: linear-gradient(90deg, transparent, #000 var(--fade), #000 calc(100% - var(--fade)), transparent); }

.product { background: #f1ede4; isolation: isolate; }
.product img { mix-blend-mode: multiply; }
```

The border counts too: with a 1 px border, the space between the two curves is the gap plus 1 px, which is too small to see. With a thicker border, add it to the gap.

## When a screen looks fine but is hard to use

These are not extra checks. Use them to explain a problem that people report, or that shows when you try the main task yourself. Report anything that needs a layout change instead of making it.

| Law | What it says | What to look for |
|---|---|---|
| **Fitts** | Bigger, closer targets are faster to hit | The main action is small or far from where the hand is. The clickable area can be larger than the visible button, at least 44 px on touch |
| **Hick** | More choices mean slower decisions | Several equal buttons. Make one primary, and move the rare ones into a menu |
| **Miller** | People hold only a few things in mind at once | Long codes and forms with no groups. Split them into chunks. It is about memory, so it is not a reason to cap a visible menu at seven items |
| **Doherty** | Past about 400 ms, waiting breaks the flow | Slow actions with no response. Show something at once, even if the result comes later |
| **Postel** | Accept messy input, return clean output | A phone or card field that rejects spaces. Accept them, tidy the value, and show it formatted |
| **Jakob** | People expect your site to work like the others they use | A moved cart, an unusual icon, a logo that does not lead home. Be original elsewhere |
| **Tesler** | Some complexity cannot be removed, only moved | People working out what the system already knows: time zone, card type, city from postcode. Fill it in and let them change it |
| **Occam** | Of two designs that do the job, take the simpler | Anything nobody would miss. Never cut labels, errors, prices or a way back to look clean |
| **Progressive disclosure** | Show the basics first, the rest on request | Advanced settings open by default. Do not hide costs, limits or anything most people need |
| **Recognition over recall** | Choosing is easier than remembering | A step that needs a code or a choice from an earlier screen. Show it again, and offer recent items |
| **Visual hierarchy** | Size, weight and contrast set the reading order | Blur your eyes. If two things compete for first place, turn one down |
| **Von Restorff** | The one that differs is remembered | Three highlighted plans or four badges. Highlight one thing per view, and never by color alone |
| **Similarity** | Things that look the same seem to do the same | Links styled like plain text, or labels styled like buttons |
| **Common region** | A shared box reads as one group | Boxes inside boxes. Try spacing first, and add a border only when it is not enough |
| **Serial position** | The first and last items are remembered best | The key link lost in the middle of a menu. In a long list people search, use an order they can predict instead |
| **Goal gradient** | People speed up as the end gets closer | Long tasks with no sense of progress. Show real steps, and never a faked head start |
| **Peak-end** | People judge an experience by its strongest moment and its end | A bare "Success" after a purchase. Say what happens next. Fix the worst moment before decorating the best |
| **Feedback** | Every action needs a visible answer | A tap that changes nothing on screen. Failures need one too, with a way forward |
| **Aesthetic-usability** | Good-looking designs seem easier to use | Praise in place of evidence. Polish hides problems from testers too, so watch someone do the task |

For proximity, see check 20. These laws pull against each other: hiding options helps Hick and hurts recognition. Name the one or two that explain the problem at hand. Do not run down the list or quote laws to justify a taste.

## When checks conflict

Accessibility comes first, then the project's design system, then visual polish. For example, if a brand gray fails contrast, flag it and propose the nearest shade that passes.

## Report

Keep it short:

- **Fixed:** check, what changed, file
- **Needs your decision:** anything that affects brand, copy or missing assets
- **Not verified:** anything that could not be rendered or tested
- One line listing the checks that already passed or did not apply

Do not claim the page is flawless. Say what was checked and how.