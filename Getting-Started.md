# Getting Started with jotr

This guide will help you install and configure jotr for the first time.

## Why jotr?

jotr provides:
- ⚡ **Lightning fast** - instant startup (~5ms)
- 💾 **Lightweight** - minimal memory usage (~15MB)
- 📦 **Single binary** - no dependencies!
- 🚀 **High performance** across all operations
- 🎨 **Beautiful TUI** with modern terminal interface

## Prerequisites

**None!** jotr is a single self-contained binary with no dependencies.

Optional:
- **Text editor** - nvim/vim/code/etc. (set `$EDITOR` environment variable)
- **Go 1.21+** - only needed if building from source

## Installation

### Option 1: Using Make (Recommended)

```bash
# Clone the repository
git clone https://github.com/yourusername/jotr
cd jotr

# Build and install
make install

# Or just build locally
make build
./jotr version
```

### Option 2: Using Install Script

```bash
# Download and run install script
curl -fsSL https://raw.githubusercontent.com/yourusername/jotr/main/install.sh | bash

# Or clone and run
git clone https://github.com/yourusername/jotr
cd jotr
chmod +x install.sh
./install.sh
```

### Option 3: Download Pre-built Binary

```bash
# macOS (Intel)
curl -L https://github.com/yourusername/jotr/releases/latest/download/jotr-darwin-amd64 -o jotr

# macOS (Apple Silicon)
curl -L https://github.com/yourusername/jotr/releases/latest/download/jotr-darwin-arm64 -o jotr

# Linux (x86_64)
curl -L https://github.com/yourusername/jotr/releases/latest/download/jotr-linux-amd64 -o jotr

# Make executable and move to PATH
chmod +x jotr
sudo mv jotr /usr/local/bin/
```

### Option 4: Build from Source

```bash
# Clone repository
git clone https://github.com/yourusername/jotr
cd jotr

# Build
go build -o jotr

# Install
sudo mv jotr /usr/local/bin/
```

## Configuration

After installation, run the configuration wizard:

```bash
jotr configure
```

This will guide you through setting up:
1. **Base directory** - where your notes are stored
2. **Diary directory** - where daily notes go
3. **Todo file** - your main task list
4. **PDP file** (optional) - personal development plan

Example configuration:

```
Base directory: /Users/you/Documents/Notes
Diary directory: Diary
Todo file: todo
PDP file: PDP (optional)
```

## Verify Installation

```bash
# Check version
jotr version

# Run health check
jotr check

# Show help
jotr --help
```

## Quick Start

### Create Your First Daily Note

```bash
jotr daily
```

This creates (or opens) today's note with your configured sections.

### Quick Capture

```bash
jotr capture "Meeting with team at 2pm"
```

Adds a quick note to today's daily note.

### Search Your Notes

```bash
jotr search "project"
```

### View Task Summary

```bash
jotr summary
```

### Check Your Streak

```bash
jotr streak
```

## Common Commands

```bash
jotr daily              # Open today's note
jotr daily --yesterday  # Open yesterday's note
jotr note create        # Create a new note
jotr search "query"     # Search all notes
jotr capture "text"     # Quick capture
jotr tags list          # List all tags
jotr summary            # Task summary
jotr stats              # Task statistics
jotr sync               # Sync tasks to todo list
jotr streak             # Show daily note streak
jotr calendar           # Calendar view
jotr list               # List recent notes
jotr check              # Health check
```

## Next Steps

- Read the [Commands](Commands) reference
- Learn about [Configuration](Configuration) options
- See [Examples](Examples) for common workflows
- Check the [FAQ](FAQ) for common questions



## Troubleshooting

### Command not found

Make sure `/usr/local/bin` is in your PATH:

```bash
echo $PATH
```

If not, add to your `~/.zshrc` or `~/.bashrc`:

```bash
export PATH="/usr/local/bin:$PATH"
```

### Permission denied

Make sure the binary is executable:

```bash
chmod +x /usr/local/bin/jotr
```

### Config not found

Run the configuration wizard:

```bash
jotr configure
```

Or manually create `~/.config/jotr/config.json`.

## Getting Help

```bash
jotr --help              # Show all commands
jotr <command> --help    # Show command help
jotr check               # Run health check
```

For more help, see the [FAQ](FAQ) or open an issue on GitHub.

