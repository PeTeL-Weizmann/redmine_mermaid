# Redmine Mermaid

A Redmine plugin that renders [Mermaid](https://mermaid.js.org/) diagrams in Markdown (CommonMark) code blocks. Write fenced code blocks with the `mermaid` language tag and they render as SVG diagrams when viewing issues, wiki pages, and anywhere else Redmine processes Markdown.

Claude Code assisted with the implementation.

## Requirements

- Redmine 5.0+ or 6.0+
- Ruby 3.0+
- CommonMark text formatting enabled (Administration > Settings > General > Text formatting)
- Internet access (Mermaid.js is loaded from jsDelivr CDN)

## Compatibility

| Plugin Version | Redmine    | Ruby |
|----------------|------------|------|
| 1.0.0          | 5.x / 6.x | 3.0+ |

## Screenshots

### Wiki Page

Flowchart and sequence diagrams rendered on a wiki page. Regular code blocks (e.g. Ruby) are unaffected.

![Wiki page with mermaid diagrams](screenshots/wiki_page.png)

### Issue Page

Mermaid diagrams in issue descriptions render identically.

![Issue page with mermaid diagrams](screenshots/issue_page.png)

### Sequence Diagrams

Advanced sequence diagrams with participants, activation boxes, alt/else blocks, loops, and notes.

![Sequence diagrams](screenshots/sequence_diagrams.png)

## Supported Diagram Types

All diagram types supported by Mermaid.js v11 work out of the box, including:

- Flowchart / Graph
- Sequence Diagram
- Class Diagram
- State Diagram
- Entity Relationship Diagram
- Gantt Chart
- Pie Chart
- Git Graph
- Mindmap
- Timeline

See the [Mermaid documentation](https://mermaid.js.org/intro/) for the full list and syntax reference.

## Installation

1. Clone the repository into your Redmine plugins directory:

   ```bash
   cd /path/to/redmine/plugins
   git clone https://github.com/enricohuang/redmine_mermaid.git
   ```

2. Restart Redmine:

   ```bash
   touch tmp/restart.txt
   ```

No database migrations are required.

## Usage

In any Markdown text field (issue description, wiki page, comments, etc.), write a fenced code block with the `mermaid` language tag:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[OK]
    B -->|No| D[Try Again]
    D --> B
```
````

When the page is viewed, the code block is replaced with a rendered SVG diagram.

## How It Works

1. Redmine's CommonMark pipeline converts `` ```mermaid `` blocks into `<pre><code data-language="mermaid">` HTML elements
2. The plugin hooks into `view_layouts_base_html_head` to inject a `<script type="module">` on every page
3. The script imports Mermaid.js from jsDelivr CDN, finds all `<code data-language="mermaid">` elements, and replaces them with rendered SVG diagrams
4. Pages without mermaid blocks have no rendering overhead (the script exits early)

Non-mermaid code blocks are completely unaffected.

## Uninstallation

1. Remove the plugin directory:

   ```bash
   rm -rf plugins/redmine_mermaid
   ```

2. Restart Redmine.

No database rollback is needed since the plugin has no migrations.

## License

MIT License - see [LICENSE](LICENSE) for details.
