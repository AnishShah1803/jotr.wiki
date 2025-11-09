# Command Reference

Complete reference for all jotr commands.

## Daily Notes

### `jotr daily`
Open today's daily note.

**Aliases:** `jotr d`

**Options:**
- `--prompt` - Run morning prompts
- `--yesterday` - Open yesterday's note
- `-d, --day DAY` - Specific day (1-31)
- `-m, --month MONTH` - Specific month (1-12)
- `-y, --year YEAR` - Specific year
- `-p, --path-only` - Open month folder

**Examples:**
```bash
jotr daily                    # Today
jotr daily --prompt           # With prompts
jotr daily --yesterday        # Yesterday
jotr d -d 15 -m 3 -y 2024    # Specific date
```

### `jotr daily config`
Configure daily note template.

**Options:**
- `--weekday` - Configure weekday template
- `--weekend` - Configure weekend template

**Examples:**
```bash
jotr daily config             # Default template
jotr daily config --weekday   # Mon-Fri template
jotr daily config --weekend   # Sat-Sun template
```

### `jotr daily review`
Run evening review prompts.

**Example:**
```bash
jotr daily review
```

## Notes

### `jotr note create`
Create a new note from template.

**Options:**
- `--name NAME` - Note name
- `--type TYPE` - Template type

**Example:**
```bash
jotr note create
jotr note create --name BUG-123 --type work_tickets
```

### `jotr note open`
Open an existing note (fuzzy find).

**Example:**
```bash
jotr note open
jotr note open BUG-123
```

### `jotr note backlinks <note>`
Show notes that link to this note.

**Example:**
```bash
jotr note backlinks BUG-123
```

### `jotr note meta <note>`
View or update note metadata.

**Options:**
- `--set KEY=VALUE` - Set metadata field
- `--get KEY` - Get metadata field

**Examples:**
```bash
jotr note meta BUG-123
jotr note meta BUG-123 --set status=done
jotr note meta BUG-123 --get priority
```

## Search

### `jotr search <query>`
Search notes.

**Aliases:** `jotr find`

**Filters:**
- `--status STATUS` - Filter by status
- `--priority PRIORITY` - Filter by priority
- `--tag TAG` - Filter by tag
- `--after DATE` - After date (YYYY-MM-DD)
- `--before DATE` - Before date
- `--in PATH` - In directory
- `--daily` - Daily notes only
- `--regex` - Use regex

**Output:**
- `--count` - Show count only
- `--files` - Show file paths
- `--json` - JSON output

**Examples:**
```bash
jotr search "database"
jotr search "bug" --status in-progress --priority P1
jotr search "BUG-\d+" --regex
jotr search "meeting" --after 2025-01-01 --before 2025-01-31
```

## Capture

### `jotr capture <text>`
Quick capture to today's daily note.

**Example:**
```bash
jotr capture "TODO: Review PR #123"
```

## Tags

### `jotr tags list`
List all tags with counts.

**Options:**
- `--sort count` - Sort by frequency
- `--sort name` - Sort alphabetically

**Example:**
```bash
jotr tags list
jotr tags list --sort count
```

### `jotr tags find <tag>`
Find notes with specific tag.

**Example:**
```bash
jotr tags find bug
```

## Templates

### `jotr template list`
List all available templates.

**Example:**
```bash
jotr template list
```

### `jotr template from <note>`
Create template from existing note.

**Example:**
```bash
jotr template from BUG-123
```

### `jotr template export <name>`
Export template to JSON.

**Options:**
- `--output FILE` - Output file

**Example:**
```bash
jotr template export bug-investigation --output template.json
```

### `jotr template import <file>`
Import template from JSON.

**Example:**
```bash
jotr template import template.json
```

## Dashboard

### `jotr` or `jotr dashboard`
Open interactive dashboard.

**Quick Actions:**
- `[d]` - Daily note
- `[n]` - New note
- `[t]` - Todo
- `[s]` - Search
- `[q]` - Quit

## Bulk Operations

### `jotr bulk set`
Update metadata for multiple notes.

**Options:**
- `--set KEY=VALUE` - Set field
- `--filter KEY=VALUE` - Filter notes
- `--dry-run` - Preview changes

**Example:**
```bash
jotr bulk set --set status=done --filter priority=P1
```

### `jotr bulk tag`
Add or remove tags.

**Actions:**
- `add <tag>` - Add tag
- `remove <tag>` - Remove tag

**Options:**
- `--filter KEY=VALUE` - Filter notes
- `--dry-run` - Preview changes

**Examples:**
```bash
jotr bulk tag add archived --filter status=done
jotr bulk tag remove old --filter status=cancelled
```

### `jotr bulk archive`
Archive multiple notes.

**Options:**
- `--filter KEY=VALUE` - Filter notes
- `--older-than DAYS` - Older than N days
- `--dry-run` - Preview changes

**Example:**
```bash
jotr bulk archive --filter status=done --older-than 90
```

### `jotr bulk undo`
Undo last bulk operation.

**Example:**
```bash
jotr bulk undo
```

## Graph

### `jotr graph <note>`
Show relationship graph.

**Aliases:** `jotr g`

**Options:**
- `--full` - Detailed view
- `--export FILE` - Export to Graphviz DOT

**Example:**
```bash
jotr graph BUG-123
jotr graph BUG-123 --full
jotr graph BUG-123 --export graph.dot
```

### `jotr graph path <note1> <note2>`
Find connection path between notes.

**Example:**
```bash
jotr graph path BUG-123 Investigation-DB
```

### `jotr graph cluster <note>`
Show related notes cluster.

**Options:**
- `--depth N` - Connection depth (default: 1)

**Example:**
```bash
jotr graph cluster BUG-123 --depth 2
```

---

Continue to [Commands Part 2](Commands-Part-2) for more commands.

