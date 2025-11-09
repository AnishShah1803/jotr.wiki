# Features

jotr includes 20 major features designed to make note-taking powerful and efficient.

## 1. Enhanced Search with Filters

Search notes with powerful filters:
- Filter by status, priority, tags
- Date range filtering
- Directory filtering
- Regex support
- Multiple output formats (text, JSON, count)

**Example:**
```bash
jotr search "database" --status in-progress --priority P1
```

## 2. Quick Capture

Quickly capture thoughts without opening an editor:
```bash
jotr capture "Meeting notes: Discussed new feature"
```

Appends to today's daily note instantly.

## 3. Tags System

Organize notes with hashtags:
- Automatic tag extraction from `#tag` syntax
- List all tags with counts
- Find notes by tag
- Sort by name or frequency

**Example:**
```bash
jotr tags list
jotr tags find bug
```

## 4. Backlinks

See which notes link to a specific note:
```bash
jotr note backlinks BUG-123
```

Shows all notes that contain `[[BUG-123]]`.

## 5. Advanced Templates

Create notes from customizable templates:
- Multiple template types (work tickets, investigations, etc.)
- Frontmatter with metadata
- Pattern-based naming
- Interactive prompts

**Example:**
```bash
jotr note create
# Select template and fill in details
```

## 6. Streaks/Habits Tracking

Track your daily note streak:
```bash
jotr streak
```

Shows current streak, longest streak, and calendar visualization.

## 7. Scheduled Notes

Schedule reminders for specific dates:
```bash
jotr schedule "Review quarterly goals" --date 2025-03-31
```

Reminders appear when opening that day's note.

## 8. Frontmatter/Metadata

YAML frontmatter for structured metadata:
```yaml
---
status: in-progress
priority: P1
tags: [bug, frontend]
created: 2025-01-15
---
```

Update metadata from command line:
```bash
jotr note meta BUG-123 --set status=done
```

## 9. Interactive Dashboard

Visual dashboard with statistics:
```bash
jotr
# or
jotr dashboard
```

Shows:
- Daily note streak
- Task statistics
- Note counts by type
- Top tags
- Recent activity
- Quick actions

## 10. Bulk Operations

Update multiple notes at once:
```bash
# Update metadata
jotr bulk set --set status=done --filter priority=P1

# Add tags
jotr bulk tag add archived --filter status=done

# Archive notes
jotr bulk archive --filter status=done --older-than 90

# Undo last operation
jotr bulk undo
```

## 11. Relationship Graph

Visualize note connections:
```bash
# Simple graph
jotr graph BUG-123

# Full graph with details
jotr graph BUG-123 --full

# Find connection path
jotr graph path BUG-123 Investigation-DB

# Show cluster
jotr graph cluster BUG-123 --depth 2

# Export to Graphviz
jotr graph BUG-123 --export graph.dot
```

## 12. Smart Search

Advanced search capabilities:
- Fuzzy finding
- Filter by metadata
- Date ranges
- Directory scoping
- Regex patterns
- Multiple output formats

## 13. Note Aliases

Create shortcuts for frequently accessed notes:
```bash
# Create alias
jotr alias add todo Work/todo.md

# Use alias
jotr note open todo

# Dynamic date aliases
jotr alias add today "Diary/{year}/{month_num}-{month_abbr}/{date}.md"
```

## 14. Template Creation from Notes

Extract templates from existing notes:
```bash
jotr template from BUG-123
```

Creates a reusable template based on the note's structure.

## 15. Enhanced Fuzzy Finding

Intelligent note finding:
- Fuzzy matching
- Multiple search strategies
- Handles various naming patterns
- Works across all commands

## 16. Note Validation & Health Check

Check note quality and find issues:
```bash
# Check single note
jotr check BUG-123

# Check all notes
jotr check --all

# Specific checks
jotr check --broken-links
jotr check --orphaned
jotr check --missing-metadata
jotr check --typos
```

Validates:
- Frontmatter YAML
- Required metadata fields
- Broken `[[links]]`
- Orphaned notes
- Tag typos

## 17. Command Shortcuts

Create custom command shortcuts:
```bash
# Create shortcut
jotr shortcut add bug "note create work_tickets"

# Use shortcut
jotr bug

# With parameters
jotr shortcut add ticket "note create work_tickets --name {1}"
jotr ticket BUG-126
```

## 18. Daily Note Templates & Prompts

Structured daily notes with prompts:
```bash
# Configure template
jotr daily config

# Open with prompts
jotr daily --prompt

# Evening review
jotr daily review
```

Features:
- Different templates for weekday/weekend
- Morning and evening prompts
- Customizable sections
- Auto-fill responses

## 19. Git Integration (Optional)

Version control for your notes:
```bash
# Enable (disabled by default)
jotr configure git

# View history
jotr git history BUG-123

# Show changes
jotr git diff BUG-123

# Restore version
jotr git restore BUG-123 --version a1b2c3d

# Commit changes
jotr git commit
```

## 20. Help & Cheat Sheet

Comprehensive help system:
```bash
# Quick reference
jotr help

# Command-specific help
jotr help daily

# All commands
jotr help all

# Generate cheat sheet
jotr cheatsheet --output cheatsheet.md
```

---

See [Commands](Commands) for detailed command reference and [Examples](Examples) for common workflows.

