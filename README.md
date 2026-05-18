# ai-ds-builder

**By Stadion**

A white-label AI skill for analysing client design systems and building Figma pages from them. Works for any football club or sports organisation — Manchester City, Liverpool, Inter Miami, Al-Hilal, or anyone else.

---

## What it does

1. **Connects** to a client's Figma design system files (core, football, video, hospitality, etc.)
2. **Analyses** every component in every file — understanding not just dimensions but purpose and use cases
3. **Builds** any page your client needs directly in their Figma file, using their exact components
4. **Writes copy** into every text node as a placeholder (swap fonts afterwards)

---

## How to use

### New client setup

Open a new Claude Code session in a fresh folder and say:

```
Follow the ds-init skill at ~/projects/ai-ds-builder/skill/ds-init.md and set up a new client project.
```

Claude will ask you:
- Client name
- Where to create the project folder
- Figma file URLs for each design system (core, football, video, etc.)
- The Figma file and page to build into

It will then analyse all connected files and build the vault. This takes 30–90 minutes. You don't need to stay — Claude works through it and reports when done.

### Building a page (existing client)

Open a Claude Code session in the client's project folder. The CLAUDE.md there tells Claude everything it needs. Then just say:

```
Build me a History page
Build me a Partners page
Create a Stadium page
Make a Trophy Cabinet page
```

Claude reads the vault, reasons about what the page needs, picks the right components, builds in Figma, and writes the copy.

---

## Project structure (per client)

```
~/clients/{client-name}/
├── CLAUDE.md                ← generated on init, client-specific
├── .ds-config.json          ← Figma file keys, component IDs, font map
├── _vault/
│   ├── index.md             ← auto-maintained index
│   ├── components/
│   │   ├── core/            ← one .md per component
│   │   ├── football/
│   │   ├── video/
│   │   └── hospitality/
│   ├── tokens/
│   │   ├── core/
│   │   └── ...
│   └── cross-system/
├── _pages/                  ← record of every page built
├── _reference/
│   ├── imagery/
│   ├── logos/
│   ├── crests/
│   └── sponsors/
└── _temp/
```

---

## Skill files in this repo

```
ai-ds-builder/
├── README.md                      ← you are here
├── skill/
│   └── ds-init.md                 ← the full skill (init + build workflows)
└── templates/
    ├── CLAUDE.md                  ← client CLAUDE.md template
    ├── ds-config.json             ← client config template
    ├── vault-index.md             ← vault index template
    └── vault-component.md         ← component doc template
```

---

## Font handling

Client brand fonts (e.g. 29LT Bukra, custom display fonts) are Figma org/cloud fonts that the plugin cannot load. The skill writes copy using **Inter** as a placeholder, mapping weights:

| Brand font type | Inter weight |
|----------------|-------------|
| Display / brand | Bold |
| SemiBold / Wide | Semi Bold |
| Regular body | Regular |

After copy is confirmed, swap fonts globally in Figma:
**Edit → Find and Replace Font → Inter → [brand font]**

---

## Requirements

- Claude Code with Figma MCP server connected
- Figma files must be accessible via the MCP server
- For building pages: the build target Figma file must have the client's design system libraries enabled

---

## Reference implementation

The Al-Hilal FC project (`ai-projects-al-hilal`) is the reference implementation. All patterns, workflows, and the vault format were developed and validated there first.
