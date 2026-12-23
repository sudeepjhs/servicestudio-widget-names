# servicestudio-widget-names

**Readable widget trees for OutSystems 11, named as they are built.**

An agent skill that names every new widget in Service Studio by its purpose, so you can understand a screen or block from its widget tree without opening each widget.

## Before and after

```text
Before                      After

Container                   SearchResults
└─ If                       └─ If_HasError
   ├─ Container                ├─ ErrorState
   │  ├─ Expression            │  ├─ ErrorMessage
   │  └─ Button                │  └─ Button_TryAgain
   │     └─ Text               │     └─ TryAgainLabel
   └─ Table                    └─ Table_Inbound
```

## What it does

- **Names widgets as they are created**, in the same edit, without being asked.
- **Describes intent, not appearance**: `ErrorState`, not `CenteredBox` or `Container2`.
- **Follows your conventions** when the block or screen already has a naming style.
- **Leaves existing names alone** unless you ask for a rename, because expressions, CSS and JavaScript may depend on them.

## Requirements

- Claude Code
- OutSystems 11 Service Studio, with its MCP server connected
- The `servicestudio-mcp-oml` skill from [OutSystems/outsystems11-mcp](https://github.com/OutSystems/outsystems11-mcp)

## Installation

Clone or download this repository, open a terminal in its folder, and copy `SKILL.md` into your personal skills folder.

**Windows (PowerShell)**

```powershell
$dest = "$env:USERPROFILE\.claude\skills\servicestudio-widget-names"
New-Item -ItemType Directory -Force $dest
Copy-Item SKILL.md $dest
```

**macOS and Linux**

```bash
mkdir -p ~/.claude/skills/servicestudio-widget-names
cp SKILL.md ~/.claude/skills/servicestudio-widget-names/
```

To share the skill with a team, copy `SKILL.md` to `.claude/skills/servicestudio-widget-names/` in your project instead.

If the skill isn't listed, start a new session.

## Usage

The skill loads when you ask for new or restructured UI in Service Studio:

> Add an error state with a "Try again" button to `MyBlock`.

To name the widgets in an existing block, ask for it:

> Name the widgets in the widget tree of `MyBlock`.

You can also run it directly with `/servicestudio-widget-names`.

## Naming patterns

| Widget | Pattern | Example |
|---|---|---|
| If | `If_` + what is true in the True branch | `If_NoResults` |
| Container | its state, section or content | `ErrorState`, `SearchBar` |
| Button, Link | `Button_` / `Link_` + the action | `Button_TryAgain` |
| Input, Checkbox, Dropdown | type + `_` + the field | `Input_TrackingNumber` |
| Table, List | `Table_` / `List_` + the records | `Table_Inbound` |
| Expression | the value it shows | `InboundItemCount` |
| Text | what it labels + `Label` or `Text` | `TryAgainLabel` |
| Icon, Image | its meaning + `Icon` / `Image` | `SearchIcon` |
| Block instance | its role on this screen | `LoadingSpinner` |

See [SKILL.md](SKILL.md) for the full rules. To use your own conventions, edit the table there.

## Optional: check it before every UI change

To have this skill considered before each UI change, add this row to the table of sibling skills near the top of `servicestudio-mcp-oml/SKILL.md`:

```markdown
> | any new widget of any type, or the user asks to tidy the widget tree | `servicestudio-widget-names` | name it by its intent |
```

Updating `servicestudio-mcp-oml` can remove this row. If it does, add it again.

---

Built in collaboration with Claude. This is a personal project and is not affiliated with or endorsed by OutSystems.
