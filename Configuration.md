# Configuration

jotr is configured through a JSON file located at `~/.config/jotr/config.json`.

## Configuration Wizard

The easiest way to configure jotr is to run the wizard:

```bash
jotr configure
```

This will guide you through all configuration options.

## Configuration File Location

- **Config file:** `~/.config/jotr/config.json`
- **Data directory:** `~/.local/share/jotr/`
- **Aliases:** `<base_dir>/.jotr-aliases.json`
- **Shortcuts:** `<base_dir>/.jotr-shortcuts.json`

## Configuration Structure

```json
{
  "base_dir": "/path/to/notes",
  "diary_dir": "Diary",
  "task_section": "Tasks",
  "daily_note_sections": ["Gratitude", "Goals", "Notes", "Reflection"],
  "daily_note_dir_pattern": "{year}/{month_num}-{month_abbr}",
  "daily_note_template": {
    "sections": [...],
    "prompts": {...},
    "weekday_sections": [...],
    "weekend_sections": [...]
  },
  "git": {
    "enabled": false,
    "auto_commit": false,
    "auto_commit_frequency": "manual"
  },
  "frontmatter": {
    "fields": {...}
  },
  "templates": {...}
}
```

## Core Settings

### `base_dir`
Base directory for all notes.

**Example:**
```json
"base_dir": "/Users/username/Documents/Notes"
```

### `diary_dir`
Directory for daily notes (relative to base_dir).

**Example:**
```json
"diary_dir": "Diary"
```

### `task_section`
Name of the task section in notes.

**Example:**
```json
"task_section": "Tasks"
```

### `daily_note_sections`
Sections to include in daily notes (legacy, use `daily_note_template` instead).

**Example:**
```json
"daily_note_sections": ["Gratitude", "Goals", "Notes"]
```

### `daily_note_dir_pattern`
Pattern for organizing daily notes.

**Available variables:**
- `{year}` - 2025
- `{month_num}` - 01
- `{month_abbr}` - Jan
- `{day}` - 15

**Example:**
```json
"daily_note_dir_pattern": "{year}/{month_num}-{month_abbr}"
```

## Daily Note Template

Configure structured daily notes with prompts.

```json
"daily_note_template": {
  "sections": [
    {"name": "Gratitude", "type": "list"},
    {"name": "Goals", "type": "tasks"},
    {"name": "Notes", "type": "freeform"},
    {"name": "Reflection", "type": "freeform"}
  ],
  "prompts": {
    "morning": [
      {"section": "Gratitude", "question": "What are you grateful for today?"},
      {"section": "Goals", "question": "What's your main goal today?"}
    ],
    "evening": [
      {"section": "Reflection", "question": "What went well today?"},
      {"section": "Reflection", "question": "What could be improved?"}
    ]
  },
  "weekday_sections": [
    {"name": "Goals", "type": "tasks"},
    {"name": "Meetings", "type": "list"},
    {"name": "Tasks", "type": "tasks"}
  ],
  "weekend_sections": [
    {"name": "Reflection", "type": "freeform"},
    {"name": "Planning", "type": "freeform"}
  ]
}
```

**Section types:**
- `list` - Bullet list (starts with `- `)
- `tasks` - Task list (starts with `- [ ] `)
- `freeform` - Empty section

## Git Integration

Configure optional git integration.

```json
"git": {
  "enabled": false,
  "auto_commit": false,
  "auto_commit_frequency": "manual"
}
```

**Options:**
- `enabled` - Enable git integration (default: false)
- `auto_commit` - Auto-commit changes (default: false)
- `auto_commit_frequency` - When to commit: `manual`, `daily`, `on-edit`

**Enable with:**
```bash
jotr configure git
```

## Frontmatter Fields

Define metadata fields for notes.

```json
"frontmatter": {
  "fields": {
    "status": {
      "type": "enum",
      "values": ["todo", "in-progress", "done", "cancelled"],
      "required": false
    },
    "priority": {
      "type": "enum",
      "values": ["P0", "P1", "P2", "P3"],
      "required": false
    },
    "tags": {
      "type": "array",
      "required": false
    },
    "created": {
      "type": "date",
      "required": false
    }
  }
}
```

**Field types:**
- `enum` - One of specified values
- `array` - List of values
- `date` - Date value
- `string` - Text value

## Templates

Define note templates.

```json
"templates": {
  "work_tickets": {
    "name": "Work Tickets",
    "frontmatter": {
      "status": "todo",
      "priority": "P2",
      "tags": [],
      "created": "{date}"
    },
    "patterns": [
      {
        "name": "Bug",
        "pattern": "BUG-{ticket_number}",
        "template": [
          "## Description",
          "",
          "## Steps to Reproduce",
          "",
          "## Expected Behavior",
          "",
          "## Actual Behavior",
          "",
          "## Investigation",
          "",
          "## Solution"
        ]
      }
    ]
  }
}
```

## Environment Variables

jotr respects these environment variables:

- `XDG_CONFIG_HOME` - Config directory (default: `~/.config`)
- `XDG_DATA_HOME` - Data directory (default: `~/.local/share`)
- `EDITOR` - Text editor (default: `nvim`)

## Reconfiguring

To reconfigure jotr:

```bash
jotr configure
```

Your existing config will be backed up before changes.

## Manual Editing

You can manually edit the config file:

```bash
nvim ~/.config/jotr/config.json
```

**Note:** Invalid JSON will cause errors. Validate your JSON before saving.

## Backup

Always backup your config before major changes:

```bash
cp ~/.config/jotr/config.json ~/.config/jotr/config.json.backup
```

---

See [Getting Started](Getting-Started) for initial setup or [Examples](Examples) for usage examples.

