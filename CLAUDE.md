# CLAUDE.md - AI Assistant Guide for KanTanMarkdown

## Project Overview

**KanTanMarkdown** (かんたんMarkdown) is a self-contained, single-file Markdown editor and previewer that runs entirely in the browser. The project's unique architecture inlines all CSS, JavaScript, and assets into a single HTML file, making it portable and easy to distribute.

- **Version**: v1.20160412.01
- **License**: MIT License (Copyright 2016 tatesuke)
- **Language**: Japanese (UI and documentation)
- **Repository**: https://github.com/tatesuke/KanTanMarkdown
- **Live Demo**: http://tatesuke.github.io/KanTanMarkdown/

## Core Architecture

### Single-File Design Philosophy

The entire application is built as a single, self-contained HTML file. This is achieved through:

1. **Inline Embedding**: All assets (CSS, JS, images) are embedded directly into the HTML during build
2. **Base64 Encoding**: Binary assets are base64-encoded for embedding
3. **No External Dependencies**: Once built, the HTML file requires no external resources to function
4. **Editions**: Different editions include/exclude features to manage file size

### Key Components

- **Editor**: Custom textarea enhancement with undo/redo, auto-indent, tab handling
- **Previewer**: Live Markdown preview using marked.js
- **Attachment System**: Supports file attachments via Blob URLs
- **Update Mechanism**: Self-updating capability (experimental)

## Directory Structure

```
KanTanMarkdown/
├── .gitignore
├── Gruntfile.js           # Grunt build configuration
├── LICENSE                # MIT License
├── README.md              # Japanese documentation
├── package.json           # Node.js dependencies
├── package-lock.json
│
├── dist/                  # Build output directory
│   ├── ktm-dev.html       # Development build (uncompressed)
│   ├── ktm-lite.html      # Lite edition (smallest, no syntax highlighting/diagrams)
│   ├── ktm-std.html       # Standard edition (with syntax highlighting)
│   ├── ktm-full.html      # Full edition (all features)
│   ├── kantanUpdate.js    # Auto-update script
│   └── temp/              # Temporary build files (gitignored)
│
└── src/                   # Source files
    ├── ktm.html           # Main HTML template
    ├── kantanVersion.txt  # Version string
    ├── kantanUpdate.js    # Update script source
    ├── kantanDrawer.html  # Drawer component HTML
    │
    ├── css/
    │   ├── kantan.css     # Main application styles
    │   ├── drawer.css     # Drawer component styles
    │   ├── previewer.css  # Preview area styles
    │   └── hljs.css       # Syntax highlighting styles
    │
    └── js/
        ├── kantanMarkdown.js      # Main application logic
        ├── kantanEditor.js        # Editor enhancements
        ├── kantanDrawer.js        # Image editor/drawer
        ├── marked.min.js          # Markdown parser
        ├── highlight.min.js       # Syntax highlighting
        ├── raphael.min.js         # SVG library for diagrams
        ├── underscore.min.js      # Utility library
        ├── sequence-diagram-min.js # Sequence diagram support
        └── flowchart.js           # Flowchart support
```

## Build System

### Prerequisites

```bash
# Install Node.js, then install grunt-cli globally
npm install -g grunt-cli

# Install project dependencies
npm install
```

### Build Commands

| Command | Description |
|---------|-------------|
| `grunt` | Watch mode: auto-builds ktm-dev.html on file changes |
| `grunt build` | Builds all editions (dev, lite, std, full) + update script |
| `grunt build-dev` | Builds only development edition (fast, uncompressed) |
| `grunt build-lite` | Builds lite edition (no syntax highlighting/diagrams) |
| `grunt build-std` | Builds standard edition (with syntax highlighting) |
| `grunt build-full` | Builds full edition (all features) |
| `grunt build-updateJs` | Builds auto-update script |

### Build Process Flow

1. **Clean**: Remove temp directory
2. **Copy**: Copy src/ to dist/temp/src/
3. **Minify** (production builds):
   - CSS: `cssmin` task compresses CSS files
   - JS: `uglify` task compresses JavaScript files
4. **Feature Removal** (lite/std editions):
   - Remove unwanted script tags and dependencies
   - Replace CSS content with empty strings
5. **Inline**: Embed all external resources into ktm.html
6. **Replace**: Set edition string (`__KANTAN_EDITION__`)
7. **Copy**: Move final HTML to dist/

### Edition Differences

| Edition | Size | Syntax Highlighting | Diagrams | Use Case |
|---------|------|---------------------|----------|----------|
| **dev** | Largest | ✓ | ✓ | Development (uncompressed) |
| **lite** | Smallest | ✗ | ✗ | Minimal footprint |
| **std** | Medium | ✓ | ✗ | Standard use |
| **full** | Large | ✓ | ✓ | Full features |

## Development Workflow

### Making Changes

1. **Edit source files** in `src/` directory:
   - `src/ktm.html` for HTML structure
   - `src/css/*.css` for styling
   - `src/js/*.js` for functionality

2. **Run watch mode** for rapid iteration:
   ```bash
   grunt
   ```
   This auto-rebuilds `dist/ktm-dev.html` on any file change.

3. **Test** by opening `dist/ktm-dev.html` in a browser.

4. **Build all editions** before committing:
   ```bash
   grunt build
   ```

### File Modification Guidelines

#### HTML Template (`src/ktm.html`)

- Uses special `<inline src="path" />` tags that get replaced during build
- Structure is divided into:
  - Navigation bar
  - Attachment area
  - Editor tabs (Markdown/CSS)
  - Previewer
  - Popup menus
  - Hidden areas (dialogs, drawer)

#### JavaScript Files

Key files to understand:

- **`kantanMarkdown.js`**: Main application controller
  - Browser compatibility shims (Firefox innerText, Blob support)
  - View-only mode for incompatible browsers (Safari, IE9)
  - Event system (`on()` function)
  - Update system
  - File save/load logic

- **`kantanEditor.js`**: Textarea enhancements
  - Tab key handling (insert tab or spaces)
  - Multi-line indent/outdent (Tab/Shift+Tab with selection)
  - Auto-indent
  - Undo/redo system
  - Scroll position management

- **`kantanDrawer.js`**: Image editing functionality

#### CSS Files

- **`kantan.css`**: Main application layout and styling
- **`drawer.css`**: Image editor/drawer component
- **`previewer.css`**: Markdown preview area (user-customizable)
- **`hljs.css`**: Syntax highlighting themes (can be emptied for lite edition)

### Key Conventions

1. **No External Dependencies in Built Files**: All resources must be inlineable
2. **Browser Compatibility**: Must support Chrome, Firefox, Edge (view-only for Safari/IE9)
3. **Japanese UI**: All user-facing strings are in Japanese
4. **Edition Markers**: Use `__KANTAN_EDITION__` placeholder for edition string
5. **Feature Detection**: Gracefully degrade for browsers without Blob support
6. **Version Format**: `v1.YYYYMMDD.NN` (e.g., v1.20160412.01)

### Testing Checklist

When making changes, verify:

- [ ] `ktm-dev.html` works in Chrome/Firefox/Edge
- [ ] All editions build successfully
- [ ] File save/load functionality works
- [ ] Markdown preview updates correctly
- [ ] Attachment system works (drag-drop, paste)
- [ ] Keyboard shortcuts function (ESC, F1, F2, F5, Ctrl+S)
- [ ] Editor features work (tab, indent, undo/redo)
- [ ] No console errors

## Common Development Tasks

### Adding a New Feature

1. Determine which editions should include it
2. Add code to appropriate source files
3. If adding new dependencies, update Gruntfile.js:
   - Add inline directive to `src/ktm.html`
   - Add removal steps for editions that shouldn't include it
4. Test in dev build first
5. Build all editions and verify file sizes

### Updating Dependencies

```bash
# Update a minified library
# 1. Download new version
# 2. Replace in src/js/
# 3. Rebuild
grunt build
```

### Modifying the Build Process

Edit `Gruntfile.js`:
- **clean**: Temp directory cleanup
- **copy**: File copying tasks
- **cssmin**: CSS minification
- **uglify**: JS minification
- **replace**: Text replacement (feature removal, edition markers)
- **inline**: Inline embedding of resources
- **watch**: File watching configuration

### Debugging Build Issues

1. Check `dist/temp/` directory (not cleaned on errors)
2. Run individual tasks:
   ```bash
   grunt copy:beforeBuild
   grunt inline:makeKtmHtml
   ```
3. Compare built HTML with source template

## Important Files Reference

### Configuration Files

- **`Gruntfile.js`**: Complete build configuration
- **`package.json`**: Node.js dependencies (all devDependencies)
- **`.gitignore`**: Excludes `dist/temp/` and `node_modules/`

### Source Files

- **`src/ktm.html`**: Main template (lines 1-100+ shown in analysis)
- **`src/kantanVersion.txt`**: Single-line version string
- **`src/kantanUpdate.js`**: Auto-update mechanism

### Build Artifacts

All in `dist/` directory:
- **`ktm-*.html`**: Standalone Markdown editor files
- **`kantanUpdate.js`**: Auto-update script (loaded from GitHub Pages)

## Git Workflow

### Branch Strategy

- **main/master**: Stable releases
- **Feature branches**: `claude/claude-md-*` for AI-assisted development

### Committing Changes

```bash
# After making changes and testing
grunt build              # Build all editions
git add .
git commit -m "Description in English or Japanese"
git push -u origin <branch-name>
```

### Current Branch

- Branch: `claude/claude-md-mhzhcqm70xm6663w-01SKCfckLMYTqj4NabMZao4g`
- Status: Clean working directory

## Language and Localization

The application is entirely in Japanese:

- UI elements (buttons, menus, dialogs)
- Documentation (README.md)
- Comments in code (mixed Japanese/English)
- Error messages and prompts

When modifying UI text, maintain Japanese language consistency.

## Dependencies

### Build-Time (devDependencies)

- **grunt**: ^1.0.4 - Task runner
- **grunt-contrib-clean**: ^1.0.0 - Clean temp files
- **grunt-contrib-concat**: ^1.0.0 - Concatenate files
- **grunt-contrib-copy**: ^0.8.2 - Copy files
- **grunt-contrib-cssmin**: ^0.14.0 - Minify CSS
- **grunt-contrib-uglify**: ^0.11.1 - Minify JavaScript
- **grunt-contrib-watch**: ^0.6.1 - Watch for file changes
- **grunt-inline**: ^0.3.6 - Inline resources into HTML
- **grunt-text-replace**: ^0.4.0 - Text replacement

### Runtime (Embedded in Build)

- **marked.min.js**: Markdown parser
- **highlight.min.js**: Syntax highlighting (optional in lite)
- **raphael.min.js**: SVG library for diagrams (optional in lite/std)
- **underscore.min.js**: Utility functions (optional in lite/std)
- **sequence-diagram-min.js**: Sequence diagrams (optional in lite/std)
- **flowchart.js**: Flowcharts (optional in lite/std)

## Troubleshooting

### Build Fails

- Ensure Node.js and grunt-cli are installed
- Run `npm install` to ensure dependencies are up to date
- Check Gruntfile.js syntax
- Verify all source files exist

### Browser Compatibility Issues

- Check browser console for errors
- Verify Blob API support
- Test download attribute support (Safari limitation)
- Check for Firefox-specific issues (innerText polyfill)

### File Size Too Large

- Use lite or std edition
- Consider removing unused features
- Verify minification is working (cssmin, uglify)

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always build before committing**: Run `grunt build` to ensure all editions work
2. **Test dev build first**: Use `grunt build-dev` for rapid iteration
3. **Respect the single-file architecture**: Don't introduce external dependencies
4. **Maintain edition differences**: Consider which editions should have new features
5. **Preserve Japanese UI**: Keep all user-facing text in Japanese
6. **Update version**: Increment `src/kantanVersion.txt` for releases
7. **Check browser compatibility**: Test in multiple browsers
8. **Document changes**: Update README.md if adding major features

### Common Pitfall Avoidance

- **Don't** edit files in `dist/` directly - they're auto-generated
- **Don't** add runtime dependencies via npm - embed them in src/js/
- **Don't** use ES6+ features - target IE compatibility
- **Don't** break the inline build process - verify `<inline>` tags work
- **Don't** assume modern browser features - check for fallbacks

### Recommended Approach for Changes

1. Read relevant source files in `src/`
2. Make changes
3. Run `grunt` in watch mode
4. Test `dist/ktm-dev.html` in browser
5. If working, run `grunt build` to build all editions
6. Test each edition briefly
7. Commit with descriptive message
8. Push to designated branch

## Additional Resources

- **GitHub Repository**: https://github.com/tatesuke/KanTanMarkdown
- **Live Demo**: http://tatesuke.github.io/KanTanMarkdown/
- **Markdown Syntax Help**: http://tatesuke.github.io/KanTanMarkdown/syntax.html

## Version History

See README.md for detailed release notes. Current version: v1.20160412.01

Major milestones:
- v1.20160412.01: File ordering, auto-close tags
- v1.20160401.01: IE compatibility fix
- v1.20160227.01: Auto-update feature (experimental)
- v1.20160214.02: Edition system introduced, jQuery removed
- v1.20160125.01: Initial release

---

**Last Updated**: 2025-11-14 (Auto-generated for AI assistants)
