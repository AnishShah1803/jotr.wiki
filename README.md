# jotr Wiki

This is the wiki repository for jotr. These files will be pushed to the GitHub wiki.

## Wiki Pages

- **Home.md** - Wiki home page with overview
- **Getting-Started.md** - Installation and setup guide
- **Features.md** - Complete feature list with descriptions
- **Commands.md** - Command reference (part 1)
- **Commands-Part-2.md** - Command reference (part 2)
- **Configuration.md** - Configuration guide
- **Examples.md** - Common workflows and examples
- **FAQ.md** - Frequently asked questions

## Publishing to GitHub Wiki

When you're ready to publish:

1. **Create the main jotr repository on GitHub**

2. **Enable wiki on the repository**
   - Go to repository Settings
   - Scroll to Features
   - Check "Wikis"

3. **Clone the wiki repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/jotr.wiki.git
   ```

4. **Copy these files to the cloned wiki repo**
   ```bash
   cp *.md /path/to/jotr.wiki/
   cd /path/to/jotr.wiki/
   ```

5. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial wiki content"
   git push origin master
   ```

6. **View your wiki**
   - Visit: `https://github.com/YOUR_USERNAME/jotr/wiki`

## Local Structure

This folder is organized alongside the main jotr code:

```
jotr-repos/
├── jotr/           # Main code repository
│   ├── main.go
│   ├── cmd/
│   ├── internal/
│   ├── go.mod
│   └── ...
│
└── jotr.wiki/      # Wiki repository (this folder)
    ├── Home.md
    ├── Getting-Started.md
    ├── Features.md
    └── ...
```

## Editing

To edit wiki pages:

1. Edit the markdown files locally
2. Commit and push changes
3. Changes appear immediately on GitHub wiki

## Notes

- GitHub wikis use their own separate git repository
- The wiki repo URL is: `https://github.com/YOUR_USERNAME/jotr.wiki.git`
- Wiki pages are not included when users clone the main jotr repository
- Users can view the wiki on GitHub web interface

