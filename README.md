# Daily Journal

A simple daily-journal blogging app in **one HTML file**, built with Bootstrap 5. There is nothing to install and no server: open it in a browser and start writing. Entries are stored in your browser's `localStorage`.

**Author:** Raghavan M (context, prompt, spec), with Claude (drafting)  
**Current version:** v1.13 (26 Dec 2026)

## Features

- Entries with date and time, subject, author, rich text and tags
- Code blocks with syntax colouring, a language label and a Copy button
- Search by words or `#tag`, filter by date range, sort by date
- Tag cloud, bookmarks and overview counts
- Five entries per page with numbered pagination
- Export and import as JSON (import merges, it does not replace)
- Dark and light themes
- Separate pages for New entry, Design and Version History
- Ten sample posts for trying it out

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Explore the sample posts, then choose **New entry**.

An internet connection is needed: Bootstrap, the editor and the diagram libraries load from CDNs.

> If you downloaded the dated file (`..._DailyJournal_v1.13.html`), rename it to `index.html`.

## Screen layout

```
+--------------------------------------------------+
| Daily Journal v1.13              top menu bar    |
+-------------+------------------------------------+
| Overview    | Page: Journal                      |
| Bookmarks   |   Search and filter, Entries       |
| Tag cloud   | Page: New / Edit entry             |
| Contents    | Page: Design                       |
|             | Page: Version History              |
+-------------+------------------------------------+
| Footer: name, version, author, date and time     |
+--------------------------------------------------+
```

## Data flow

```mermaid
flowchart LR
  F[Entry form] -->|save| S[(localStorage)]
  S -->|load| L[Entry list]
  Q[Search and filters] -->|narrow| L
  S -->|export| J[JSON file]
  J -->|import and merge| S
```

## Your data

| Task | How |
|---|---|
| Back up | **Export** downloads a JSON file |
| Restore or move browsers | **Import** that JSON file |
| Start again with samples | **Data → Reset to sample posts** |
| Empty the journal | **Data → Clear all data** |

- Entries stay in your browser. They are **not** written into the HTML file.
- Clearing your browser's site data deletes them, so export regularly.
- A browser may keep separate storage for each file or address. If the journal looks empty after a move, import your backup.
- Importing a file with your own entries removes the sample posts you have not edited.
- To keep samples out of a backup, choose **Remove sample posts** before exporting.

**Do not commit your backups.** Add this to `.gitignore`:

```gitignore
journal-backup_*.json
```

### Entry format

Each item in the exported `entries` array looks like this:

```json
{
  "id": "m1abc2def",
  "dateTime": "2026-12-26T08:30",
  "subject": "Morning walk",
  "author": "Raghs",
  "content": "Plain text, used for search",
  "contentHtml": "<p>Formatted text, shown on screen</p>",
  "contentDelta": [{ "insert": "Editor format\n" }],
  "tags": ["health", "personal"],
  "createdAt": "2026-12-26T03:00:00.000Z",
  "updatedAt": "2026-12-26T03:00:00.000Z",
  "bookmarked": false
}
```

## Publish with GitHub Pages

1. Commit `index.html`, this `README.md` and `.gitignore`.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.

Visitors get the sample posts, and whatever they write stays in their own browser.

## Built with

Bootstrap 5.3, Quill 2, highlight.js, DOMPurify, Mermaid, PlantUML (rendered through Kroki) and the JetBrains Mono font.

## Roadmap

- Statistics by tag, year and author
- MEBN version (MongoDB, Express, Bootstrap, Node.js)

```mermaid
flowchart LR
  B[Bootstrap UI] -->|REST| E[Node.js + Express] --> M[(MongoDB)]
```
