# Frequently Asked Questions

## General

### What is jotr?

jotr is a command-line note-taking system designed for developers and power users. It combines the simplicity of plain text markdown files with powerful features like templates, search, linking, and visualization.

### Why command-line?

- **Fast** - No GUI overhead, instant access
- **Keyboard-driven** - No mouse needed
- **Scriptable** - Automate your workflows
- **Universal** - Works over SSH, in terminals, everywhere
- **Focused** - No distractions

### What does "jotr" mean?

jotr is short for "jotter" - a notebook for jotting down notes.

### Is jotr free?

Yes! jotr is open source. [Add license details]

## Installation

### What are the requirements?

- No runtime dependencies! jotr is a single binary
- nvim (Neovim) for editing (or configure your preferred editor)
- fzf (optional but recommended) for fuzzy finding
- git (optional) for version control

### Can I use a different editor?

Currently jotr is configured to use nvim. Support for other editors may be added in the future. You can modify the code to use your preferred editor.

### Where are my notes stored?

Your notes are stored in plain markdown files in the directory you specify during configuration (typically `~/Documents/Notes` or similar).

### Where is the configuration stored?

- Config: `~/.config/jotr/config.json`
- Data: `~/.local/share/jotr/`
- Binary: `~/.local/bin/jotr`

## Usage

### How do I start?

1. Install jotr: `./install.sh`
2. Configure: `jotr configure`
3. Create daily note: `jotr daily`
4. Get help: `jotr help`

### Can I use jotr with existing notes?

Yes! Point jotr to your existing notes directory during configuration. jotr works with standard markdown files.

### How do I link notes?

Use wiki-style links: `[[Note Name]]` or `[[BUG-123]]`

jotr will find the note using fuzzy matching.

### How do tags work?

Use hashtags in your notes: `#bug #performance #frontend`

jotr automatically extracts and indexes them.

### What's the difference between aliases and shortcuts?

- **Aliases** - Shortcuts for note paths (e.g., `todo` → `Work/todo.md`)
- **Shortcuts** - Shortcuts for commands (e.g., `bug` → `note create work_tickets`)

### How do I search notes?

```bash
# Basic search
jotr search "keyword"

# With filters
jotr search "keyword" --status done --priority P1

# By tag
jotr tags find bug
```

### Can I use jotr without fzf?

Yes, but fuzzy finding won't work. You'll need to provide exact note names.

## Features

### Do I need to enable git?

No, git integration is optional and disabled by default. Enable it with `jotr configure git` if you want version control.

### How do templates work?

Templates define the structure for new notes. They include:
- Frontmatter (metadata)
- Section structure
- Naming patterns

Create notes from templates with `jotr note create`.

### What are daily note prompts?

Prompts are questions that help you fill in your daily note:
- Morning: "What are you grateful for today?"
- Evening: "What went well today?"

Enable with `jotr daily --prompt` or `jotr daily review`.

### How does the graph work?

The graph visualizes connections between notes based on `[[links]]`. Use:
- `jotr graph <note>` - Show connections
- `jotr graph path <note1> <note2>` - Find path
- `jotr graph cluster <note>` - Show related notes

### What's the difference between `jotr help` and `jotr --help`?

- `jotr help` - User-friendly guide with examples
- `jotr --help` - Technical reference with all flags

## Troubleshooting

### Command not found

Make sure `~/.local/bin` is in your PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### nvim not opening

Install neovim:
```bash
brew install neovim  # macOS
sudo apt install neovim  # Linux
```

### fzf not working

Install fzf:
```bash
brew install fzf  # macOS
sudo apt install fzf  # Linux
```

### "Note not found" errors

jotr uses fuzzy finding. Try:
- Using more specific names
- Checking the note exists: `ls ~/Documents/Notes`
- Using full path

### Config errors

Validate your JSON:
```bash
cat ~/.config/jotr/config.json | python -m json.tool
```

If invalid, restore backup:
```bash
cp ~/.config/jotr/config.json.backup ~/.config/jotr/config.json
```

### Git not working

1. Check git is installed: `git --version`
2. Enable git integration: `jotr configure git`
3. Check git is enabled in config: `"git": {"enabled": true}`

## Customization

### Can I customize templates?

Yes! Edit `~/.config/jotr/config.json` or use `jotr template from <note>` to create templates from existing notes.

### Can I change daily note structure?

Yes! Use `jotr daily config` to configure sections and prompts.

### Can I use different naming patterns?

Yes! Templates support custom naming patterns with variables like `{ticket_number}`, `{date}`, etc.

### Can I customize the dashboard?

Currently the dashboard is not customizable, but this may be added in the future.

## Data & Privacy

### Where is my data?

All your notes are stored locally in plain markdown files. Nothing is sent to external servers.

### Can I sync notes?

jotr doesn't include built-in sync, but you can:
- Use git to sync between machines
- Use Dropbox/iCloud/OneDrive for the notes directory
- Use any file sync solution

### Can I export my notes?

Your notes are already in plain markdown format! They're portable and can be used with any markdown editor.

### What if I want to stop using jotr?

Your notes are plain markdown files. You can:
- Use them with any markdown editor
- Keep using them without jotr
- No lock-in!

## Contributing

### How can I contribute?

- Report bugs on GitHub
- Request features
- Submit pull requests
- Improve documentation

### I found a bug!

Please open an issue on GitHub with:
- Description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Your environment (OS, jotr version, terminal, etc.)

### I have a feature request!

Open an issue on GitHub describing:
- The feature you'd like
- Why it would be useful
- How you envision it working

---

Still have questions? Open an issue on GitHub or check the [Commands](Commands) reference.

