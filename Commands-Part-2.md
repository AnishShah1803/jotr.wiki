# Command Reference (Part 2)

Continuation of command reference.

## Aliases

### `jotr alias add <name> <target>`
Create note alias.

**Example:**
```bash
jotr alias add todo Work/todo.md
jotr alias add today "Diary/{year}/{month_num}-{month_abbr}/{date}.md"
```

### `jotr alias list`
List all aliases.

**Example:**
```bash
jotr alias list
```

### `jotr alias remove <name>`
Remove alias.

**Aliases:** `jotr alias rm`

**Example:**
```bash
jotr alias remove todo
```

## Shortcuts

### `jotr shortcut add <name> <command>`
Create command shortcut.

**Example:**
```bash
jotr shortcut add bug "note create work_tickets"
jotr shortcut add ticket "note create work_tickets --name {1}"
```

### `jotr shortcut list`
List all shortcuts.

**Example:**
```bash
jotr shortcut list
```

### `jotr shortcut remove <name>`
Remove shortcut.

**Aliases:** `jotr shortcut rm`

**Example:**
```bash
jotr shortcut remove bug
```

## Check

### `jotr check <note>`
Check note health.

**Example:**
```bash
jotr check BUG-123
```

### `jotr check --all`
Check all notes.

**Options:**
- `--broken-links` - Check broken links only
- `--orphaned` - Check orphaned notes only
- `--missing-metadata` - Check missing metadata only
- `--typos` - Check tag typos only
- `--json` - JSON output

**Examples:**
```bash
jotr check --all
jotr check --broken-links
jotr check --orphaned
jotr check --all --json > report.json
```

## Git Integration

### `jotr configure git`
Enable/configure git integration.

**Example:**
```bash
jotr configure git
```

### `jotr git history <note>`
Show note history.

**Options:**
- `--today` - Today's changes
- `--week` - This week's changes

**Examples:**
```bash
jotr git history BUG-123
jotr git history --today
jotr git history --week
```

### `jotr git diff <note>`
Show changes.

**Example:**
```bash
jotr git diff BUG-123
```

### `jotr git restore <note>`
Restore previous version.

**Options:**
- `--version HASH` - Git commit hash

**Example:**
```bash
jotr git restore BUG-123 --version a1b2c3d
```

### `jotr git commit`
Commit changes.

**Options:**
- `--message MSG` - Commit message

**Examples:**
```bash
jotr git commit
jotr git commit --message "Updated investigation notes"
```

### `jotr git status`
Show git status.

**Example:**
```bash
jotr git status
```

## Other Commands

### `jotr sync`
Sync notes (placeholder for future sync functionality).

**Example:**
```bash
jotr sync
```

### `jotr summary`
Show note summary.

**Options:**
- `--month MONTH` - Specific month
- `--year YEAR` - Specific year

**Example:**
```bash
jotr summary
jotr summary --month 3 --year 2024
```

### `jotr streak`
Show daily note streak.

**Example:**
```bash
jotr streak
```

### `jotr calendar`
Show calendar view.

**Options:**
- `--month MONTH` - Specific month
- `--year YEAR` - Specific year

**Example:**
```bash
jotr calendar
jotr calendar --month 3 --year 2024
```

### `jotr schedule <text>`
Schedule a reminder.

**Options:**
- `--date DATE` - Date (YYYY-MM-DD)
- `--time TIME` - Time (HH:MM)

**Example:**
```bash
jotr schedule "Review quarterly goals" --date 2025-03-31
```

## Help

### `jotr help`
Show quick reference.

**Example:**
```bash
jotr help
```

### `jotr help <command>`
Show command-specific help.

**Available topics:**
- daily, search, templates, shortcuts
- tags, capture, dashboard, bulk
- graph, check, git

**Example:**
```bash
jotr help daily
jotr help search
```

### `jotr help all`
Show all commands.

**Example:**
```bash
jotr help all
```

### `jotr cheatsheet`
Generate markdown cheat sheet.

**Options:**
- `--output FILE` - Save to file

**Examples:**
```bash
jotr cheatsheet
jotr cheatsheet --output cheatsheet.md
```

## Configuration

### `jotr configure`
Run configuration wizard.

**Aliases:** `jotr config`

**Example:**
```bash
jotr configure
```

## Global Options

These options work with most commands:

- `--help, -h` - Show help
- `--version` - Show version
- `--yesterday` - Use yesterday's date
- `--tomorrow` - Use tomorrow's date

## Exit Codes

- `0` - Success
- `1` - Error (file not found, invalid input, etc.)

---

Back to [Commands Part 1](Commands) or see [Examples](Examples) for common workflows.

