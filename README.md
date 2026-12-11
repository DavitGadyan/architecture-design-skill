# architecture-design-skill

A Claude Code skill that designs a system's architecture and delivers it as **one self-contained 2D HTML page**:

- official icons with no card around them: Azure (az-icons.com / V25), AWS, GCP, plus brand and AI-provider logos;
- labelled, directional connections;
- icons marked `+` that open to show their internal parts;
- **left-click any icon** for a popover with the exact managed service and tier, what it does, and why it matters;
- light theme by default, with a dark toggle, zoom, fullscreen and a phone layout.

Before writing the page, the skill reviews the architecture: gateways in front of what they protect, no redundant hops, every edge labelled. It also validates the layout in a headless browser: no overlaps, no edges through icons, popovers stay on screen.

## Example output

The full page is [`examples/transfers-io-architecture.html`](examples/transfers-io-architecture.html). Download it and open it in a browser.

**System map.** Official Azure icons, labelled arrows, and dashed arrows for replies and feedback:

![System map, light theme](examples/screenshots/board-light.png)

**Left-click an icon.** The popover shows the exact service, what it does and why it matters:

![Info popover on Azure Boards](examples/screenshots/popover.png)

**Icons with `+` open to show their parts.** The parts are clickable too:

![AI Gateway opened, with a part popover](examples/screenshots/expanded.png)

**Dark theme**, one click on Theme:

![System map, dark theme](examples/screenshots/board-dark.png)

## Install

```bash
git clone https://github.com/DavitGadyan/architecture-design-skill.git
mkdir -p ~/.claude/skills
ln -s "$PWD/architecture-design-skill/architecture-design" ~/.claude/skills/architecture-design
```

To install a fixed copy instead of a link to the clone, use `cp -R` in place of `ln -s`.

Requirements: `python3`, `node`, and Playwright for the layout check:

```bash
pip install playwright && python3 -m playwright install chromium
```

Restart Claude Code. The skill is now available in every project.

## Use

```
/architecture-design design a ticket-to-PR AI agent on Azure for a fintech
```

The skill also triggers on requests like "architecture diagram for our RAG bot on AWS" or "system design page for this repo". It writes `<name>.arch.js` (the editable source) and `<name>-architecture.html` (the page). To change the page, edit the `.arch.js` file and rebuild:

```bash
python3 ~/.claude/skills/architecture-design/scripts/build.py my-system.arch.js --check
```
