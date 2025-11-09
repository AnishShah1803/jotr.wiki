# Examples

Common workflows and usage examples for jotr.

## Daily Workflow

### Morning Routine

```bash
# Open today's note with prompts
jotr daily --prompt

# Prompts will ask:
# - What are you grateful for today?
# - What's your main goal today?

# Responses are automatically added to your daily note
```

### During the Day

```bash
# Quick capture thoughts
jotr capture "Meeting with John - discussed new feature"
jotr capture "TODO: Review PR #123"

# Search for something
jotr search "database migration"

# Open a work note
jotr note open BUG-123
```

### Evening Routine

```bash
# Review your day
jotr daily review

# Prompts will ask:
# - What went well today?
# - What could be improved?
# - What did you learn?
```

## Work Ticket Workflow

### Create a Bug Ticket

```bash
# Create new ticket
jotr note create

# Select: work_tickets
# Select pattern: Bug
# Enter ticket number: 123
# Fill in details

# Opens: BUG-123-<description>.md
```

### Update Ticket Status

```bash
# Start working on it
jotr note meta BUG-123 --set status=in-progress

# Mark as done
jotr note meta BUG-123 --set status=done
```

### Link Related Notes

In your note, add links:
```markdown
## Investigation

See [[Investigation-Database]] for details.
Related to [[BUG-122]].
```

### View Connections

```bash
# See what links to this ticket
jotr note backlinks BUG-123

# Visualize relationships
jotr graph BUG-123

# Find connection path
jotr graph path BUG-123 Investigation-Database
```

## Search Workflows

### Find In-Progress Work

```bash
jotr search "" --status in-progress
```

### Find High Priority Items

```bash
jotr search "" --priority P1 --status todo
```

### Find Recent Notes

```bash
jotr search "" --after 2025-01-01
```

### Find Notes by Tag

```bash
jotr tags find bug
jotr tags find performance
```

### Complex Search

```bash
# Find P1 bugs in progress from last week
jotr search "bug" \
  --status in-progress \
  --priority P1 \
  --after 2025-01-08
```

## Bulk Operations

### Archive Completed Work

```bash
# Preview what will be archived
jotr bulk archive --filter status=done --dry-run

# Actually archive
jotr bulk archive --filter status=done
```

### Update Multiple Notes

```bash
# Mark all P1 items as high priority
jotr bulk set --set priority=P0 --filter priority=P1 --dry-run
jotr bulk set --set priority=P0 --filter priority=P1
```

### Tag Old Notes

```bash
# Add 'archived' tag to old completed notes
jotr bulk tag add archived \
  --filter status=done \
  --older-than 90
```

### Undo Mistake

```bash
# Oops, undo that!
jotr bulk undo
```

## Template Workflows

### Create Custom Template

```bash
# Create a note with the structure you want
jotr note create

# Extract it as a template
jotr template from MyNote

# Now it's available for future notes
jotr template list
```

### Share Template

```bash
# Export template
jotr template export my-template --output template.json

# Share template.json with others

# They can import it
jotr template import template.json
```

## Shortcuts Workflow

### Create Personal Shortcuts

```bash
# Shortcut for creating bugs
jotr shortcut add bug "note create work_tickets"

# Shortcut for daily standup
jotr shortcut add standup "daily --prompt"

# Shortcut for reviewing work
jotr shortcut add review "search --status in-progress"

# Use them
jotr bug
jotr standup
jotr review
```

### Parameterized Shortcuts

```bash
# Create ticket with number
jotr shortcut add ticket "note create work_tickets --name {1}"

# Use it
jotr ticket BUG-126
# Expands to: jotr note create work_tickets --name BUG-126
```

## Maintenance Workflows

### Check Note Health

```bash
# Check all notes
jotr check --all

# Fix broken links
jotr check --broken-links

# Find orphaned notes
jotr check --orphaned

# Check specific note
jotr check BUG-123
```

### Git Workflow (if enabled)

```bash
# View history
jotr git history BUG-123

# See what changed
jotr git diff BUG-123

# Commit changes
jotr git commit --message "Updated investigation notes"

# Restore old version
jotr git history BUG-123  # Find hash
jotr git restore BUG-123 --version a1b2c3d
```

## Dashboard Workflow

```bash
# Open dashboard
jotr

# Quick actions:
# [d] - Open daily note
# [n] - Create new note
# [t] - Open todo
# [s] - Search
# [q] - Quit
```

## Alias Workflow

### Create Aliases for Frequent Notes

```bash
# Alias for todo list
jotr alias add todo Work/todo.md

# Alias for today (dynamic)
jotr alias add today "Diary/{year}/{month_num}-{month_abbr}/{date}.md"

# Use them
jotr note open todo
jotr note open today
```

## Investigation Workflow

### Start Investigation

```bash
# Create investigation note
jotr note create
# Select: investigations

# Link related tickets
# In the note:
# Related to [[BUG-123]] and [[BUG-124]]
```

### Track Progress

```bash
# Update status
jotr note meta Investigation-DB --set status=in-progress

# Add findings
jotr note open Investigation-DB
# Edit in nvim
```

### Visualize Connections

```bash
# See what's related
jotr graph Investigation-DB --full

# Find all related notes
jotr graph cluster Investigation-DB --depth 2
```

## Weekly Review Workflow

```bash
# See this week's changes
jotr git history --week

# Review completed items
jotr search "" --status done --after 2025-01-08

# Check streak
jotr streak

# View calendar
jotr calendar
```

---

See [Commands](Commands) for complete command reference or [FAQ](FAQ) for common questions.

