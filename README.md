<h1 align="center">design-md-skill</h1>

<p align="center">
  A Claude Code skill for websites and dashboards that look designed, not generated.<br>
  It writes a <code>DESIGN.md</code> for your project first, then builds every screen from it, motion included.
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green.svg">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-orange.svg">
  <img alt="RTL ready" src="https://img.shields.io/badge/RTL-ready-blue.svg">
</p>

<p align="center">
  <img src="assets/demo.gif" alt="A default generated dashboard, then the same brief built with the skill: page reveal and page transition" width="880">
</p>

<p align="center"><sub>Illustration: the same dashboard brief, first as default output, then built following the skill's rules.</sub></p>

---

## Quick start

One command, then ask for any page:

```bash
git clone https://github.com/emadabuselmiya/design-md-skill.git && mkdir -p ~/.claude/skills && cp -r design-md-skill/project-fit-ui-motion ~/.claude/skills/
```

```
Use project-fit-ui-motion. Read CLAUDE.md, create DESIGN.md, show me the direction, then build the dashboard home page.
```

If it makes your next project look better, a star helps other developers find it.

## Contents

- [Quick start](#quick-start)
- [The problem](#the-problem)
- [How it works](#how-it-works)
- [What you get](#what-you-get)
- [Install](#install)
- [Usage](#usage)
- [What DESIGN.md contains](#what-designmd-contains)
- [Compatibility](#compatibility)
- [Helper tools](#helper-tools)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## The problem

Ask an AI agent for a dashboard and you get the same one every time: a purple gradient, four identical stat cards, a chart and a table. Ask for a landing page and you get a centered hero with three feature cards. It works, and every client can tell where it came from.

The cause is simple. The agent starts writing UI code with no design direction, so it falls back on its defaults. This skill gives it a direction before the first line of code, and holds it to that direction for the rest of the project.

## How it works

```mermaid
flowchart LR
    A[Read CLAUDE.md<br>and the code] --> B[Research<br>real references]
    B --> C[Write DESIGN.md]
    C --> D[Build one screen<br>and check it]
    D --> E[Build the rest<br>from DESIGN.md]
    E -->|new pattern needed| C
```

1. **Understand the project.** Reads `CLAUDE.md` and the code to learn what the product is, who uses it, the stack and the language.
2. **Research references.** Looks at what you send it, the best products in the same domain, and one or two world-class sites. It takes principles from them and copies nothing.
3. **Write `DESIGN.md`.** Personality, colors, fonts, spacing, layout rules, motion rules, and what the project must not look like.
4. **Build one screen and check it.** The most important screen, with real content, all states and motion, reviewed against a checklist before anything else is built.
5. **Stay consistent.** Every later UI task reads `DESIGN.md` first. Anything new is added to the file before it is built.

## What you get

| Area | What the skill enforces |
|---|---|
| **Identity** | A color pairing and type choice tied to the project's domain, recorded once and reused everywhere |
| **Banned defaults** | A list of the patterns that give generated UI away: gradient text, emoji icons, cloned stat cards, template labels, lorem ipsum |
| **Fonts** | Chosen per project and per language, with pairing rules for bilingual sites and specific rules for Arabic |
| **Layout** | Screens built around the user's main task instead of a generic summary |
| **Dashboard motion** | A transition between pages and an ordered content reveal on every page: rows cascade, numbers count up, charts draw |
| **Public site motion** | Scroll storytelling with pinned scenes, scrubbed animation, 3D tilts and image sequences, planned as a storyboard before code |
| **Variety** | Each site gets its own concept and signature move, so two projects by the same developer don't look related |
| **Quality floor** | Contrast, keyboard focus, touch targets, form errors, performance and reduced-motion support on every screen |
| **Interface copy** | Buttons that say what they do, errors that say what to do next, real content in the product's language |
| **RTL** | Right-to-left layout, type and motion direction handled from the start |

## Install

**For all your projects**

```bash
git clone https://github.com/emadabuselmiya/design-md-skill.git
mkdir -p ~/.claude/skills
cp -r design-md-skill/project-fit-ui-motion ~/.claude/skills/
```

**For a single project** (commit it to share with your team)

```bash
git clone https://github.com/emadabuselmiya/design-md-skill.git
mkdir -p your-project/.claude/skills
cp -r design-md-skill/project-fit-ui-motion your-project/.claude/skills/
```

Start a new Claude Code session and run `/skills`. You should see `project-fit-ui-motion` in the list.

## Usage

Ask for UI work as you normally would. The skill loads when the task is a website, landing page or dashboard. To call it explicitly:

```
Use project-fit-ui-motion.
Read CLAUDE.md, create DESIGN.md and show me the direction before any code.
Then build the Orders page of the dashboard with its transition and content reveal.
```

For a public site:

```
Use project-fit-ui-motion.
Build the product landing page with scroll storytelling.
Write the scroll storyboard in DESIGN.md first and list the assets you need from me.
```

**Recommended workflow**

1. Start on a new git branch.
2. Send screenshots or links of designs you like. They carry more weight than anything else.
3. Review the direction and the first screen before the rest is built.
4. If something is off, edit `DESIGN.md`. Everything built afterwards follows it.

## What DESIGN.md contains

| Section | Purpose |
|---|---|
| Project and users | Who uses the product and the task they do most |
| Personality | Three words that every design decision is tested against |
| References | Each source, what was taken from it and what was left |
| Must not look like | The banned list, plus anything specific to the project |
| Tokens | Color, type, spacing, radius, shadow |
| Fonts | Families, weights, size scale per language, digit style |
| Layout rules | How screens are organized for this product |
| Motion | Durations, easing, the chosen library, each page's reveal |
| Scroll storyboard | Scene-by-scene plan, for public sites |
| Components | Patterns already built and where their code lives |

## Compatibility

The skill follows the stack your project already uses and does not introduce a framework for design reasons.

| Stack | Motion approach |
|---|---|
| React | Motion (formerly Framer Motion) |
| Vue | Built-in `<Transition>` and `<TransitionGroup>` |
| Laravel Blade, multi-page sites | CSS transitions and the View Transitions API |
| Scroll storytelling, any stack | GSAP with ScrollTrigger |
| 3D scenes in React | three.js with react-three-fiber |

Styling works with Tailwind or plain CSS. Tokens are defined once as CSS variables or in the Tailwind theme.

## Helper tools

The skill works on its own. If your project animates with [Motion](https://motion.dev), it also uses the official Motion AI Kit when installed (`npx motion-ai`), so the Motion code follows current APIs. The skill decides what moves and why; the kit covers how to write it.

## FAQ

**Does it work on an existing project?**
Yes. It reads the current code and brand assets first, and existing identity takes priority over its own suggestions.

**What if my project has no CLAUDE.md?**
It reads the code to understand the project and suggests adding a short description to `CLAUDE.md`.

**Can I change the design direction later?**
Edit `DESIGN.md`, or ask for a new direction. The file is updated before any code changes.

**Will it copy the designs I send as references?**
No. It extracts principles such as density, type scale and motion, and rebuilds them in your project's own identity.

**Do I need assets for the scroll-heavy pages?**
Yes. Product photos, renders, screenshots or short videos make the difference. The skill lists what it needs before building and designs around what you have.

**Is it only for Arabic or RTL projects?**
No. It works for any language. RTL support is built in because most tools treat it as an afterthought.

## Contributing

Issues and pull requests are welcome, especially:

- patterns that still come out looking generated
- font recommendations for scripts not covered yet
- stack-specific motion notes

Keep changes to `project-fit-ui-motion/SKILL.md` short and written as instructions. The file is read by the agent on every UI task.

## Credits

Built and maintained by [Emad Abuselmiya](https://github.com/emadabuselmiya), Full Stack Developer.

Some ideas build on Anthropic's `frontend-design` skill (checking a plan against the default answer, interface copy rules), and the quality checklist draws on common UX guidance also collected in the open-source `ui-ux-pro-max` skill. The process and the text are original.

## License

[MIT](LICENSE)
