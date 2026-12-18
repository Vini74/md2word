# Markdown to Word Converter

A browser-based tool that converts Markdown to Word-compatible HTML and copies it to clipboard for pasting into Microsoft Word. Supports single-file editing and batch processing of multiple files merged into one document.

## What it is

A single-page application (SPA) that runs entirely in your browser. Converts Markdown text to HTML that can be copied to clipboard and pasted into Word with formatting preserved.

## Available Versions

The application is available in two versions with different Markdown parsing libraries:

### Version 1: markdown-it based (`md2word-markdownit.html`)
- **Library**: markdown-it with extensions
- **Features**: Supports advanced Markdown features including:
  - Task lists (checkboxes)
  - Marked text (`==highlight==`)
  - Subscript and superscript
  - Definition lists
  - Inserted text (`++inserted++`)
  - Custom containers (`::: warning`, `::: info`, `::: tip`, `::: note`)
- **File**: `md2word-markdownit.html`

### Version 2: showdown based (legacy, `legacy/md2word-showdown.html`)
- **Library**: showdown.js
- **Features**: Simpler, more lightweight implementation
- **File**: `legacy/md2word-showdown.html` (archived, not developed)

**Recommendation**: Use the markdown-it version for better compatibility with advanced Markdown features.

## Key Features

### Single File Mode
- Enter Markdown in the text area
- Load individual files (.md, .markdown, .txt)
- Real-time preview
- Auto-conversion on input

### Batch Processing (Multiple Files)
- **Drag & Drop** — drop files from file explorer directly onto the queue panel
- **File picker** — select one or multiple files via dialog
- **Order management** — ↑ ↓ buttons for precise positioning
- **Sort by name** — quick alphabetical sorting
- **Automatic merging** — all files are combined and converted into one document
- **Show filename option** — checkbox to add file names before each section
- **Page breaks** — automatic page breaks between files for Word
- **Queue clearing** — "🗑️ Clear queue" button resets only the file list

### Common Features
- Convert Markdown to Word-compatible HTML with inline styles
- **Image embedding** in documents (base64 conversion)
- **Source code styling** with preserved indentation (Courier New)
- "Copy DOC to clipboard" button – for proper Word pasting
- "Copy HTML to clipboard" button – for raw HTML
- Download result as HTML file
- Support for complex structures: nested lists, tables, code blocks, quotes, images, H1-H6 headings
- **Toast notifications** — floating action messages (10 sec)
- **Status bar** — persistent current state display

### Dual Language Support (i18n)
- **Russian and English** — switch via the dropdown in the top-right corner
- **Auto-save** — selected language is saved to `localStorage` and restored on page reload
- **Full localization** — all UI elements, toast notifications, status bar, and settings switch between languages

## How to Use

### Single File
1. Open `md2word-markdownit.html` in a browser or start a local server (recommended)
2. Enter Markdown in the text area or load a file via "📂 Load Markdown"
3. Make sure "📊 Styles for Word" option is enabled (for image embedding)
4. Click "Convert" (or wait for auto-conversion)
5. Click "📋 Copy DOC to clipboard"
6. Paste (Ctrl+V) into Microsoft Word

### Multiple Files
1. Open `md2word-markdownit.html` in a browser
2. **Drop files** from your file explorer onto the "📑 File Queue" panel **OR** click "📂 Load Markdown" and select multiple files
3. Files are automatically merged and converted
4. **Reorder files** using ↑ ↓ buttons (auto-conversion triggers automatically)
5. Optionally enable "📄 Show filename" checkbox to add file name headings
6. Click "📋 Copy DOC to clipboard" and paste into Word

### File Queue Controls
| Control | Description |
|---------|-------------|
| ↑ ↓ | Move file up/down in the queue |
| ✕ | Remove file from queue |
| 🔤 Sort by name | Alphabetical sorting |
| ➕ Add more files | Append files to existing queue |
| 🗑️ Clear queue | Reset only the file list |
| 🗑️ Clear (top bar) | Reset everything (editor + queue) |

## Technical Details

- Pure HTML/CSS/JavaScript, no server-side code
- **Two parsing engine options**:
  - **markdown-it version**: Uses markdown-it 15.1.0 with extensions for advanced Markdown features
  - **showdown version (legacy)**: Uses showdown.js library (simpler implementation, archived in `legacy/`)
- Clipboard API for clipboard operations
- **Images are converted to base64** for embedding in documents (works offline in Word)
- **Code formatting preserves indentation** by replacing spaces with non-breaking spaces (U+00A0)
- All data processed locally, works completely offline

## Running

### Simple method (open file)
Just open `md2word-markdownit.html` in a browser (legacy showdown version: `legacy/md2word-showdown.html`).

⚠️ **Important**: When opening the file directly (`file://`), images may not load due to CORS restrictions.

### Recommended method (local server)
For proper image loading, start a local server:

```bash
# Python 3
python -m http.server 8000

# Bind to IPv4
python -m http.server 8000 --bind 0.0.0.0
```

Or use npx:
```bash
npx http-server
```

Then open: `http://localhost:8000/md2word-markdownit.html` (legacy showdown version: `http://localhost:8000/legacy/md2word-showdown.html`)

## Project Files

- `md2word-markdownit.html` – main application with markdown-it library
- `legacy/md2word-showdown.html` – archived legacy application with showdown library
- `lib/` – directory containing JavaScript libraries
  - `markdown-it.min.js` (15.1.0) and extensions (deflist 4.0.0, mark/ins/container 4.0.0, sub/sup 2.0.0, task-lists 2.1.1) – for markdown-it version
  - `showdown.min.js` (2.1.0) – for showdown version
- `lib/icon256.png` – example image for embedding demonstration
- `BigExample.md` – example of a complex Markdown document
- `prompt.txt` – original requirements
- `README_RU.md` – documentation in Russian
- `test1.md`, `test2.md`, `test3.md` – test files
- `tree.html` – file tree visualization

## Supported Markdown Elements

- ✅ Headings H1-H6
- ✅ **Bold text**, *italic*, ***bold italic***
- ✅ Strikethrough text
- ✅ `Inline code` and code blocks with preserved indentation
- ✅ [Links](https://example.com)
- ✅ Images (embedded in document as base64)
- ✅ Bulleted and numbered lists
- ✅ Nested lists (4+ levels)
- ✅ Checkboxes (task lists) - **markdown-it version only**
- ✅ Tables
- ✅ Quotes with nesting
- ✅ Horizontal rules
- ✅ Line breaks (two spaces at end of line)
- ✅ Special character escaping
- ✅ Marked text (`==highlight==`) - **markdown-it version only**
- ✅ Subscript and superscript - **markdown-it version only**
- ✅ Definition lists - **markdown-it version only**

## Limitations

- Advanced MultiMarkdown table syntax is not supported (markdown-it-multimd-table is incompatible with markdown-it 15)
- Requires a modern browser with Clipboard API and Drag & Drop support
- A local server is recommended for proper image loading
- showdown version has more limited Markdown feature support

## License

MIT
