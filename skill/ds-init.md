# ds-init — Design System Skill

**Version:** 1.0
**Author:** Stadion
**Purpose:** White-label skill for analysing client design systems and building Figma pages from them. Works for any football club or sports organisation client.

---

## When to invoke this skill

Invoke `ds-init` when:
- Starting a brand new client project
- A client has connected their Figma design system files and needs a vault built
- You need to add a new system (e.g. football, video) to an existing client vault

Invoke the **build** workflow (see below) when:
- The vault already exists for a client
- The user asks you to build, create, or generate a page in Figma

---

## INIT WORKFLOW

### Step 1 — Client identity

Ask:
> "What is the client name?"

> "Where should I create the project folder? (e.g. ~/projects/liverpool)"

Create the folder structure immediately using the template below. Do not wait for Figma files before creating folders.

### Step 2 — Figma system files

Ask:
> "Now connect your Figma design system files. Paste the file URL or key for each system you have — skip any that don't exist for this client."

Collect:
- Core file (shared tokens, typography, colour, spacing, icons, base components)
- Football file (match UI, stats, lineups, scores, fixtures)
- Video file (player, overlays, thumbnails, playback controls)
- Hospitality file (ticketing, lounge, VIP, booking flows)
- Any additional systems the client names (memberships, ecommerce, news, etc.)

Store all keys in `.ds-config.json` (see template).

### Step 3 — Build target

Ask:
> "Which Figma file should I build pages into? Paste the file URL or key."

> "Which page within that file? (paste the page name or ID, or say 'I'll tell you later')"

### Step 4 — Confirm and analyse

Summarise back to the user:
> "Ready to start. I'll analyse [N] system files and build [client]'s vault. This may take 30–90 minutes depending on the number of components. I'll update you as each system completes. You don't need to stay — I'll work through it."

Then run the ANALYSIS WORKFLOW for each connected system file.

---

## ANALYSIS WORKFLOW

Run this for each system file. Do not rush — thorough analysis is the entire value of this skill.

### For each Figma file:

1. **List all pages** in the file
2. **Identify component pages** — skip cover pages, notes pages, style guides unless they contain components
3. **For each component page:**
   - List all COMPONENT_SET and COMPONENT nodes
   - For each component: read all variant props, breakpoints, colourways, states
   - Understand the PURPOSE of the component — not just its dimensions, but when and why it is used
   - Note what it composes with (sub-components, parent components)
   - Note any observations, inconsistencies, or open questions
4. **For token pages** (colour, typography, spacing, icons):
   - Extract all token names and values
   - Document semantic meaning (e.g. `color.brand.primary` = primary CTA, active states)
5. **Write vault docs** for every component and token set found

### Component doc standard

Every component gets a vault doc at `_vault/components/{system}/{ComponentName}.md` with:

```markdown
# {ComponentName} — {System}

**System:** {system}
**Figma node:** {node ID}
**Last analysed:** {date}

> One-sentence description of what this component is and does.

## When to use
- Use this component when...
- Use this variant when...

## When NOT to use
- Do not use this when... (use X instead)

## Component Inventory
| Component | Figma node | Breakpoints | Variants | Notes |

## Variant Props
| Prop | Values |

## Breakpoints & Dimensions
| Breakpoint | Width | Height |

## Composition
What this component contains / what contains it.

## RTL Notes

## Open Items
```

The **"When to use / When NOT to use"** sections are critical. This is what makes page building intelligent rather than random.

### Token doc standard

Every token set gets a vault doc at `_vault/tokens/{system}/{category}.md`:

```markdown
# {Category} Tokens — {System}

**System:** {system}
**Last analysed:** {date}

| Token | Value | Usage |
```

### After each system completes

Report to the user:
> "✅ {System} complete — {N} components documented, {M} token sets documented."

Update `_vault/index.md` after every system.

### When all systems complete

Report:
> "✅ All systems analysed. {client} vault is ready.
> - Core: {N} components
> - Football: {N} components
> - (etc.)
> Total: {N} components across {N} systems.
>
> You can now ask me to build any page. Example: 'Build me a History page'"

---

## BUILD WORKFLOW

Invoke this when the vault exists and the user asks to build a page.

### Step 1 — Understand the request

User says something like: "Build me a History page" or "Create a Partners page" or "Make a Stadium page"

Ask clarifying questions only if genuinely ambiguous. For standard page types, proceed directly.

### Step 2 — Reason about the page

Before touching Figma, think:
- What is the purpose of this page? Who is it for?
- What content does it need to contain?
- What is the natural flow / section order?
- Which component TYPES would serve each section? (hero, stats, promo, carousel, accordion, etc.)

Do not invent components. Use only what is documented in the vault.

### Step 3 — Select components

Read the vault docs for this client. For each section of the page:
- Find the component that best fits the section's purpose
- Use the "When to use / When NOT to use" guidance in the vault docs
- Select the correct variant (breakpoint, colourway, state)
- Note the Figma node ID

### Step 4 — Build in Figma

Using the Figma Plugin API (use_figma tool):
- Navigate to the client's build target page
- Build the XL frame (1440px) and S frame (360px)
- Use the NavHero-Group pattern (nav + hero overlapping with negative itemSpacing)
- Stack components in logical order
- Apply footer at the bottom
- Add annotation pills for each frame

### Step 5 — Write copy

Using the setText approach (Inter font as placeholder):
- Populate all key text nodes with real, purposeful copy
- Use client name, real context — no lorem ipsum
- Map brand fonts → Inter weights:
  - Display/brand fonts → Inter Bold
  - SemiBold/Wide → Inter Semi Bold
  - Regular body → Inter Regular
- Note in the page doc that fonts need swapping: Edit → Find and Replace Font

### Step 6 — Document the built page

Save a record to `_pages/{page-name}.md`:

```markdown
# {Page Name}

**Client:** {client}
**Built:** {date}
**XL frame:** {frame ID}
**S frame:** {frame ID}

## Component stack (XL)
1. NavHero-Group (SiteHeader + {HeaderBlock variant})
2. {Component} — {why chosen}
3. ...
Footer

## Copy notes
- Fonts set to Inter — swap to {brand fonts} via Edit → Find and Replace Font

## Open items
```

---

## RESUME BEHAVIOUR

If analysis is interrupted (MCP timeout, session end, etc.):
- On next run, read `_vault/index.md` to see what is already documented
- Read `.ds-config.json` to see which systems were connected
- Skip systems already fully documented
- Resume from the first undocumented system or component

Never re-analyse a component that already has a vault doc unless the user explicitly asks for a refresh.

---

## BEHAVIOUR RULES

- Never invent component properties not visible in the Figma file
- Never use lorem ipsum — always write purposeful copy
- Always build both XL and S breakpoints
- Always use the NavHero-Group overlap pattern for nav + hero
- Always add annotation pills
- Vault docs are technical reference — concise, tables over prose
- RTL support is always required — note RTL behaviour for every component
- Flag missing components explicitly rather than silently skipping them
- Never propose design changes unless explicitly asked
