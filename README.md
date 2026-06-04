# pdf-markup-skill

**Claude skill for bulk PDF markup operations on construction drawings. No Bluebeam Max required.**

Built by [Hamza Jabbar](https://hamzajabbar.online) | AutoConst

---

## What this is

A Claude skill that performs bulk markup operations on PDF drawing sets. Does the same work the Bluebeam Max Claude integration does for markups, on a standard Claude subscription with no Bluebeam Max needed.

This is a standalone skill. It does not require the Drawing Analyzer to have run first.

---

## What it does

- Apply a stamp to every sheet in a drawing set ("Not for Construction", "Approved", "Revised", custom text)
- Add a text markup to a specified position on every sheet
- Search markups across the set by criteria and change them in bulk
- Update comment text consistently across a drawing set
- Change markup colours by filter (author, current colour, text content)
- Extract all markups from a drawing set into a register CSV

---

## What Bluebeam Max does vs what this skill does

| Task | Bluebeam Max Claude | This skill |
|------|---------------------|-----------|
| Apply stamp to all sheets | Yes | Yes |
| Bulk text edits | Yes | Yes |
| Search markups by criteria | Yes | Yes |
| Change markup colours in bulk | Yes | Yes |
| Extract markup register | Yes | Yes |
| Apply revision clouds | Limited | Yes |
| Read line types and visual symbols | No | Yes (combined with Drawing Analyzer) |
| Subscription required | Bluebeam Max | Standard Claude only |

---

## Requirements

- Claude Pro subscription
- PDF drawing set

Does not require the Drawing Analyzer. Works on any PDF.

---

## Installation

### Option A — Install as a Claude skill

1. Download `SKILL.md` from this repo
2. Open the Claude desktop app
3. Go to **Settings > Skills > Upload**
4. Select `SKILL.md`
5. Name the skill: `pdf-markup`

### Option B — Use with Antigravity

1. Copy `SKILL.md` into your project folder
2. Open the folder in Antigravity
3. Select Claude Sonnet 4.6 or Opus 4.6

---

## Usage

### Apply a stamp to all sheets

```
Use my pdf-markup skill.
Add "Not for Construction" stamp to all sheets in inputs/drawings.pdf
Save to outputs/drawings-stamped.pdf
```

### Bulk text update across markups

```
Use my pdf-markup skill.
Find every markup containing "Rev A" and replace with "Rev B".
Source: inputs/drawings.pdf
Save to outputs/drawings-updated.pdf
```

### Extract all markups to a register

```
Use my pdf-markup skill.
Extract all markups from inputs/drawings.pdf into a CSV register.
Save to outputs/markup-register.csv
```

### Change markup colours

```
Use my pdf-markup skill.
Change all red markups added by [author name] to orange.
Source: inputs/drawings.pdf
Save to outputs/drawings-recoloured.pdf
```

---

## Output files

Every operation produces two files:

- **Modified PDF** saved to `outputs/[project]-marked-up.pdf`
- **Markup register CSV** saved to `outputs/[project]-markups-register.csv` listing every change made

The original PDF is never modified.

---

## Related repos

- [construction-drawing-analyzer](https://github.com/hamzaabduljabbar/construction-drawing-analyzer) — Index drawing sets for queries
- [construction-takeoff-skill](https://github.com/hamzaabduljabbar/construction-takeoff-skill) — Quantity takeoffs from indexed drawings

---

## License

MIT

---

## Author

**Hamza Jabbar** | [hamzajabbar.online](https://hamzajabbar.online)
Building AI automations for construction firms at AutoConst.
