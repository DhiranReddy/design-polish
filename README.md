<h1 align="center">Design Polish</h1>

<p align="center">
  <b>A final polish pass that stops a generated website from looking generated.</b>
</p>

<p align="center">
  <a href="SKILL.md"><b>Read the skill</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="https://dhiranreddy.cyou">Portfolio</a>
</p>

<p align="center">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-Skill-D97757">
  <img alt="Checks: 33" src="https://img.shields.io/badge/Checks-33-0a5c36">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-000">
</p>

---

## What it does

Most generated pages fail on small things: a stray left edge, mixed grays, a button label that wraps on a phone. This skill has Claude look at the rendered page at four screen widths, run 33 checks, fix each fault at its shared source, and report what it could not verify. It refines a design. It does not redesign one.

> By **Dhiran Reddy**.

## Before and after

![A New poll form. Before: two grey boxes with no labels. After: the boxes are labelled Question and Options, with a hint below and a tinted choice.](examples/before-after.png)

A real form from [WandrAI](https://wandrai.dhiranreddy.cyou), my travel planner, filled in with the same sample text.

- **Labels stay visible.** Before, the hints vanished once you typed, so nothing said what each box was for.
- **The rule is on screen.** "Add at least two" used to appear only as an error.
- **The chosen option is clear.** Its tint was in the code, but the color did not exist in the theme, so it never showed.

On the same page, the skill also gave the empty screen a button, lined up three uneven boxes, made the vote buttons larger and moved Delete away from the main action.

## What it covers

| Area | Included |
|---|---|
| **Layout** | Alignment lines, one-line buttons, highlights, sideways scroll, `svh` screens |
| **Color and depth** | One neutral hue, eased gradients, tinted shadows, your own design tokens |
| **Type** | Readable weights, slashed zeros, hanging quote marks |
| **Motion** | Smooth frame rate, overlapping items fading as a group |
| **Accessibility** | Focus ring kept, urgency stated in words |
| **Surfaces and images** | Nested corners, see-through borders, clean gradients, icon weight, fading scroll rows, product photos |
| **Usability** | 20 laws, such as Hick, Fitts and Tesler, to explain why a good-looking screen is hard to use |
| **Sharing** | Meta tags and a preview image |
| **Text and spacing** | Alignment and weight of long text, headline spacing, button padding, baselines, number columns |
| **Color in context** | Text on colored panels, dark mode colors and layers |
| **Forms and actions** | Visible labels, buttons that say what happens, empty screens |
| **Hard to use** | Fitts, Hick, Miller, Doherty, Postel and Jakob, each with what to look for |

## Install

**Claude Code, for all your projects**

```bash
git clone https://github.com/DhiranReddy/design-polish ~/.claude/skills/design-polish
```

**With the skills CLI**

```bash
npx skills add DhiranReddy/design-polish
```

**Claude app:** download this repo as a ZIP and upload it where you manage your skills.

## Use it

Ask in plain words:

- "Polish this page before I publish it"
- "This looks vibe-coded, fix it"
- "Review the pricing page, but do not change anything"

## Limits

It cannot rescue a generic layout or weak copy. Visual checks need a browser; without one they are reported as unverified.

## More skills

[Production Ready](https://github.com/DhiranReddy/production-ready) ·
[Site Legal Check](https://github.com/DhiranReddy/site-legal-check) ·
[Premium Interactions](https://github.com/DhiranReddy/premium-interactions) ·
[Immersive Storefront](https://github.com/DhiranReddy/immersive-storefront) ·
[Remove AI Tells](https://github.com/DhiranReddy/remove-ai-tells) ·
[Design Translator](https://github.com/DhiranReddy/design-translator) ·
[SEO Launch](https://github.com/DhiranReddy/seo-launch) ·
[Site Motion](https://github.com/DhiranReddy/site-motion) ·
[UI Library Picker](https://github.com/DhiranReddy/ui-library-picker) ·
[Archive Film](https://github.com/DhiranReddy/archive-film) ·
[Animation Toolkit](https://github.com/DhiranReddy/animation-toolkit)

## License

[MIT](LICENSE) © 2026 Dhiran Reddy
