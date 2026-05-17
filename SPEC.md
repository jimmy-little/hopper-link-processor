# Hopper — Cursor Implementation Spec

> A self-hosted URL capture and enrichment daemon that routes links into an Obsidian vault as structured, wikilinked markdown notes.

---

## Overview

Hopper is a Node.js daemon that runs on a Mac. It watches an iCloud Drive queue file for incoming URLs (added by an iOS Shortcut or a CLI command), classifies each URL by content type, processes it with a type-specific enricher, and writes a structured markdown note into a designated Obsidian inbox folder.

It is designed to be self-contained, config-driven, and deployable by anyone with a Mac, an Obsidian vault, and an iCloud account.

---

## Goals

- Accept URLs from iOS (via iCloud) or desktop (via CLI)
- Classify URLs by content type and route to the appropriate processor
- Produce clean, frontmatter-rich markdown notes in Obsidian
- Apply wikilinks to terms that match existing vault note titles
- Require no external accounts, cloud services, or paid APIs
- Be configurable via a single YAML file
- Run as a persistent background daemon via launchd

---

## Non-Goals

- No iMessage integration
- No Cloudflare or other external tunnel/proxy required
- No Obsidian plugin required (file system only)
- No GUI (menubar app is out of scope for v1)

---

## Repository Structure

```
hopper/
├── config.example.yaml
├── install.sh
├── uninstall.sh
├── index.js                  # Daemon entry point
├── package.json
├── capture/
│   ├── icloud-watcher.js     # Watches queue file for new lines
│   └── cli.js                # `hopper add <url>` and other commands
├── router.js                 # Classifies URLs, dispatches to processors
├── processors/
│   ├── article.js            # Generic web articles
│   ├── youtube.js            # YouTube videos
│   ├── bsky.js               # Bluesky posts
│   ├── mastodon.js           # Mastodon posts
│   └── pdf.js                # Direct PDF links
├── enrichers/
│   └── wikilinks.js          # Scans vault index, applies [[wikilinks]]
├── writer.js                 # Writes final .md file to vault inbox
├── vault-index.js            # Builds/caches a list of note titles from vault
├── logger.js                 # Simple file + console logger
├── templates/
│   ├── article.md
│   ├── youtube.md
│   ├── social.md
│   └── pdf.md
├── shortcuts/
│   └── README.md             # Instructions for setting up the iOS Shortcut manually
└── com.hopper.daemon.plist   # launchd plist template
```

---

## Configuration (`config.example.yaml`)

User copies this to `config.yaml` and edits before running `install.sh`.

```yaml
vault:
  path: ~/Documents/Obsidian/MyVault
  inbox_folder: Inbox/Hopper        # Notes are written here
  attachment_folder: Assets/Hopper  # For any downloaded thumbnails/PDFs

capture:
  icloud_queue: ~/Library/Mobile Documents/com~apple~CloudDocs/Hopper/queue.txt
  poll_interval_ms: 5000            # How often to check the queue file

enrichment:
  wikilinks: true
  wikilink_min_chars: 5             # Don't linkify very short words
  wikilink_scan_folders:            # Only scan these vault subfolders for link candidates
    - 10 Reference
    - 20 Topics
    - 30 People
  wikilink_exclude_folders:
    - Inbox
    - Templates
    - Assets

processors:
  article:
    enabled: true
    readability: true               # Use Mozilla Readability to extract clean text
    include_excerpt: true           # Add first ~300 chars as frontmatter excerpt
  youtube:
    enabled: true
    transcript: true                # Fetch auto-generated transcript via yt-dlp
    chapters: true                  # Extract chapter markers if available
    thumbnail: false                # Download thumbnail to attachment folder
  bsky:
    enabled: true
  mastodon:
    enabled: true
  pdf:
    enabled: true
    extract_text: true              # Extract first N pages of text

logging:
  level: info                       # debug | info | warn | error
  file: ~/.hopper/hopper.log
```

---

## Capture Layer

### iCloud Queue File (`capture/icloud-watcher.js`)

- Uses `chokidar` to watch the configured `icloud_queue` file for changes
- On change, reads all lines from the file, filters non-empty lines and valid-looking URLs
- Passes each URL to the router
- **After processing, clears the file** (truncate to empty) — the queue is a drain, not a log
- Handles the case where iCloud hasn't synced yet (file may briefly appear empty then repopulate); add a short debounce (e.g., 1000ms) before reading

### iOS Shortcut Setup (`shortcuts/README.md`)

Document manual steps for creating a Shortcut:

1. Accept Share Sheet input (URLs and Safari pages)
2. Get the URL from the input
3. Append the URL as a new line to the iCloud queue file path
4. (Optional) Show a confirmation notification

The Shortcut file path must match `capture.icloud_queue` in `config.yaml`. Document the exact iCloud path format (`/var/mobile/Library/Mobile Documents/com~apple~CloudDocs/Hopper/queue.txt` on iOS).

### CLI (`capture/cli.js`)

Expose via `package.json` bin as `hopper`.

```
hopper add <url>          # Append URL to queue file (same path as iCloud watcher)
hopper process <url>      # Bypass queue; process immediately and write to vault
hopper status             # Show: queue depth, last processed URL, daemon running y/n
hopper flush              # Process all URLs currently in queue immediately
hopper index              # Rebuild the vault wikilink index
```

Use `commander` or `yargs` for argument parsing. The `add` command writes directly to the queue file so the daemon's watcher picks it up via the normal path — no separate processing pipeline.

---

## Router (`router.js`)

Receives a URL string. Returns a content type string. Dispatches to the appropriate processor.

### Classification Logic (in order)

|Pattern|Type|
|---|---|
|`youtube.com/watch`, `youtu.be/`|`youtube`|
|`bsky.app/profile/*/post/*`|`bsky`|
|Any Mastodon domain + `/@*/` (configurable domain list, or detect via API)|`mastodon`|
|URL ends in `.pdf` or Content-Type is `application/pdf`|`pdf`|
|Everything else|`article`|

For Mastodon classification: attempt a HEAD request and check if the response includes `application/activity+json` in Accept or if the domain matches a user-configured list in `config.yaml` (e.g., `mastodon.social`, `fosstodon.org`).

If classification fails or the URL is unreachable, write a minimal fallback note with just the URL and a `status: unprocessed` frontmatter field.

---

## Processor Contract

Processors are the core extension point of Hopper. Each processor is a **self-contained, independently loadable ES module**. The router, daemon, and CLI know nothing about processor internals — they only interact via the contract below.

### Design Rules

- Each processor lives in `processors/<name>.js` and has **no required imports from other Hopper modules** (no shared state, no cross-processor dependencies)
- Processors only import from `node_modules` and Node built-ins
- A processor can be added, removed, or replaced without touching any other file — only `config.yaml` and `router.js` need to know it exists
- Processors are **disabled by default** if `enabled: false` in config, or if their entry is absent entirely. The router must check this before dispatching
- Each processor is responsible for declaring its own npm dependencies in a comment block at the top of the file (see below), so contributors know what to install

### Module Shape

Every processor must export exactly this interface:

```js
// processors/example.js

/**
 * PROCESSOR: example
 * DEPENDENCIES: node-fetch, some-package
 * MATCHES: example.com URLs
 */

export const meta = {
  name: 'example',           // matches key in config.yaml processors block
  version: '1.0.0',          // semver; increment when output shape changes
  description: 'One-line description of what this processor handles',
};

/**
 * @param {string} url
 * @param {object} processorConfig  - the config.processors.<name> block
 * @returns {Promise<NoteData>}
 */
export async function process(url, processorConfig) {
  // ...
}
```

The daemon calls `process(url, config.processors[type])` — nothing else.

### NoteData Object

The object every processor must return:

```js
{
  title: String,            // Note title (used for filename and frontmatter)
  url: String,              // Original URL
  type: String,             // Processor name: 'article' | 'youtube' | 'bsky' | 'mastodon' | 'pdf'
  captured: String,         // ISO8601 timestamp of capture
  tags: Array<String>,      // Default tags to apply (e.g. ['read-later'])
  frontmatter: Object,      // All frontmatter fields as flat key/value pairs
  body: String,             // Markdown body content (pre-enrichment)
  template: String,         // Template filename to use, e.g. 'article.md'
}
```

`frontmatter` must include at minimum: `title`, `url`, `type`, `captured`. All other fields are processor-specific and will be written as-is.

### How the Router Loads Processors

The router dynamically imports processors at startup rather than hardcoding them:

```js
// router.js (pseudocode)
const PROCESSOR_DIR = './processors/';

// On startup: scan processors/ directory, import each module, register by meta.name
const registry = {};
for (const file of fs.readdirSync(PROCESSOR_DIR)) {
  const mod = await import(PROCESSOR_DIR + file);
  if (config.processors[mod.meta.name]?.enabled !== false) {
    registry[mod.meta.name] = mod;
  }
}
```

This means **adding a new processor requires only**:

1. Create `processors/newtype.js` implementing the contract
2. Add a classification rule to the router's match table (see Router section)
3. Add a `newtype: enabled: true` block to `config.yaml`

No other files change.

### Adding a Custom Processor

Third-party or personal processors can be dropped into `processors/` without forking the repo. Document this in the README: "To add a custom processor, create a file in `processors/` that implements the processor contract. Add its classification pattern to `router.js` and enable it in `config.yaml`."

---

## Processors

### `processors/article.js`

Dependencies: `node-fetch`, `@mozilla/readability`, `jsdom`

Steps:

1. Fetch URL HTML
2. Parse with `jsdom` + `Readability` to extract: title, byline, excerpt, content (as HTML)
3. Convert content HTML to markdown using `turndown`
4. Extract: published date (look for `<meta property="article:published_time">`), site name (`og:site_name`), author (`og:article:author` or byline)
5. Return NoteData with body = cleaned markdown article text

Frontmatter fields:

```yaml
title:
url:
type: article
author:
site:
published:
captured:
excerpt:
tags: [read-later]
status: unread
```

### `processors/youtube.js`

Dependencies: `yt-dlp` (system binary, checked at startup), `node-fetch` (for oEmbed fallback)

Steps:

1. Run `yt-dlp --dump-json <url>` to extract metadata (title, uploader, upload_date, description, chapters, duration, thumbnail_url)
2. If `transcript: true` in config: run `yt-dlp --write-auto-sub --sub-format vtt --skip-download --output /tmp/hopper-%(id)s <url>`, then parse the `.vtt` file into clean timestamped text (strip duplicate lines that VTT often contains)
3. If `chapters: true` and chapters exist: format as a markdown list with timestamps
4. Build body: chapters list (if any), then transcript (if any)

Frontmatter fields:

```yaml
title:
url:
type: youtube
channel:
uploaded:
captured:
duration:
tags: [watch-later]
status: unwatched
```

Note: `yt-dlp` must be installed separately. Check for it at daemon startup and warn clearly if missing. Document installation (`brew install yt-dlp`) in README.

### `processors/bsky.js`

Dependencies: `node-fetch`

Steps:

1. Parse the post URL to extract handle and post rkey (e.g., `bsky.app/profile/alice.bsky.social/post/abc123`)
2. Use the public AT Protocol API (no auth required for public posts): `GET https://public.api.bsky.app/xrpc/app.bsky.feed.getPostThread?uri=at://<did>/app.bsky.feed.post/<rkey>`
3. Resolve handle → DID first: `GET https://public.api.bsky.app/xrpc/com.atproto.identity.resolveHandle?handle=<handle>`
4. Extract: text, author display name, handle, created_at, like count, repost count, embedded images (alt text only), any link card title/description
5. If post has a reply parent, optionally fetch and include it as context

Frontmatter fields:

```yaml
title: "Post by @<handle>"
url:
type: bsky
author:
handle:
posted:
captured:
tags: [social]
```

Body: post text verbatim, then any link card as a blockquote, then image alt texts as a list.

### `processors/mastodon.js`

Dependencies: `node-fetch`

Steps:

1. Parse URL to extract instance domain and status ID (e.g., `mastodon.social/@alice/1234567890`)
2. Use Mastodon's public API (no auth needed for public posts): `GET https://<instance>/api/v1/statuses/<id>`
3. Extract: content (HTML), account display name, username, created_at, media attachments (descriptions)
4. Convert content HTML to plain markdown (strip tags, preserve links)

Frontmatter fields:

```yaml
title: "Post by @<username>@<instance>"
url:
type: mastodon
author:
handle:
instance:
posted:
captured:
tags: [social]
```

### `processors/pdf.js`

Dependencies: `node-fetch`, `pdf-parse`

Steps:

1. Download PDF to a temp file
2. Extract text from first N pages (configurable, default 3) using `pdf-parse`
3. Use first non-empty line as title fallback if no metadata title exists
4. Extract PDF metadata: Title, Author, CreationDate if available

Frontmatter fields:

```yaml
title:
url:
type: pdf
author:
captured:
tags: [read-later]
status: unread
```

Body: extracted text excerpt.

---

## Wikilink Enricher (`enrichers/wikilinks.js`)

### Vault Index (`vault-index.js`)

- On startup (and on `hopper index`), recursively scan configured `wikilink_scan_folders` in the vault
- For each `.md` file, collect:
    - The filename without extension (as the note title)
    - Any `aliases` frontmatter values
- Build a sorted array of candidate terms, longest first (to prefer longer matches over shorter substring matches)
- Cache to `~/.hopper/vault-index.json` with a timestamp
- Rebuild if cache is older than 24 hours or if `hopper index` is run manually

### Enrichment Pass

Receives the body markdown string and the vault index.

Algorithm:

1. For each candidate term (longest first):
    - Build a case-insensitive regex: `\b<term>\b`
    - Replace first occurrence only in the body with `[[<term>]]`
    - (Only first occurrence per note to avoid over-linking)
2. Skip matches inside existing `[[...]]` blocks, code blocks, or URLs
3. Skip terms shorter than `wikilink_min_chars` config value
4. Return enriched body string

This is intentionally conservative. It does not add links to headings or frontmatter.

---

## Writer (`writer.js`)

Receives NoteData (with enriched body). Writes a `.md` file to the vault inbox.

### Filename

`YYYY-MM-DD <sanitized-title>.md`

Sanitize title: strip characters not safe for filenames, truncate to 60 chars, trim whitespace.

If a file with that name already exists, append `2`, `3`, etc.

### File Format

```markdown
---
<frontmatter key/value pairs from NoteData>
---

<body>

---
*Captured by Hopper on <date>*
```

### Template System

Templates in `templates/` are used as the structural scaffold. They use simple `{{variable}}` placeholders that the writer substitutes before writing. Processors populate NoteData; the writer merges it into the template. Users can customize templates.

---

## Daemon (`index.js`)

Entry point. On startup:

1. Load and validate `config.yaml` (error loudly if required fields are missing)
2. Check for `yt-dlp` binary if YouTube processor is enabled
3. Build vault index (or load from cache)
4. Start iCloud queue watcher
5. Log startup summary to console and log file

Process one URL at a time (no concurrency needed for v1). Log each step.

---

## Installation (`install.sh`)

```bash
#!/bin/bash
# 1. Check for Node.js >= 18
# 2. npm install
# 3. If config.yaml doesn't exist, copy config.example.yaml → config.yaml and prompt user to edit
# 4. Create iCloud queue file and parent folder if they don't exist
# 5. Create ~/.hopper/ directory for logs and cache
# 6. Substitute vault path into com.hopper.daemon.plist and copy to ~/Library/LaunchAgents/
# 7. launchctl load ~/Library/LaunchAgents/com.hopper.daemon.plist
# 8. Print next steps: edit config.yaml, set up iOS Shortcut (link to shortcuts/README.md)
```

`uninstall.sh` reverses steps 6–7 and optionally removes `~/.hopper/`.

---

## launchd Plist (`com.hopper.daemon.plist`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.hopper.daemon</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/local/bin/node</string>
    <string>HOPPER_PATH/index.js</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>StandardOutPath</key>
  <string>HOPPER_LOG_PATH/stdout.log</string>
  <key>StandardErrorPath</key>
  <string>HOPPER_LOG_PATH/stderr.log</string>
</dict>
</plist>
```

`install.sh` substitutes `HOPPER_PATH` and `HOPPER_LOG_PATH` before copying.

---

## Dependencies

|Package|Purpose|
|---|---|
|`chokidar`|File watching|
|`node-fetch`|HTTP requests|
|`@mozilla/readability`|Article text extraction|
|`jsdom`|DOM parsing for Readability|
|`turndown`|HTML → Markdown|
|`pdf-parse`|PDF text extraction|
|`js-yaml`|Config file parsing|
|`commander`|CLI argument parsing|
|`gray-matter`|Frontmatter parsing (for vault index scan)|
|`date-fns`|Date formatting|

System dependencies (documented in README, not npm):

- `yt-dlp` — required for YouTube processor (`brew install yt-dlp`)
- Node.js >= 18

---

## Error Handling

- If a processor throws, log the error and write a minimal fallback note:
    
    ```yaml
    ---title: "Failed capture"url: <url>type: unknowncaptured: <date>status: errorerror: <error message>---
    ```
    
- Never lose a URL silently. If writing to vault fails, log the URL and NoteData to `~/.hopper/failed.log`
- Queue file is only cleared after all URLs in the batch are processed (or fallback-written)

---