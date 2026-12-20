# gridreport

Scan a live site for its brand identity (colors + logo), save it as a reusable
PDF theme, then render any Markdown file into a styled PDF using that theme.

## Learning a theme and rendering a report

The two commands share a theme directory. Learning saves the visual assets once. Rendering reuses them for any number of Markdown files.

```mermaid
flowchart TD
    A["learn: website and brand name"] --> B["Read page styles and logo"]
    B --> C["Apply supplied color and logo overrides"]
    C --> D{"Usable theme?"}
    D -->|No| E["Report missing values for correction"]
    D -->|Yes| F[("Saved brand theme")]
    G["render: Markdown and output path"] --> H{"Pandoc and WeasyPrint available?"}
    H -->|No| I["Show dependency instructions"]
    H -->|Yes| J{"Brand selected?"}
    J -->|No| K["Use bundled theme"]
    J -->|Yes| L["Resolve the named theme"]
    F --> L
    L --> M["Prepare styles and header with report title"]
    K --> M
    M --> N["Pandoc converts the document"]
    N --> O["WeasyPrint lays out the PDF"]
    O --> P["Write the requested file"]
```

See [theme learning](gridreport/learn.py) and [PDF rendering](gridreport/render.py) for the two entry points.

## Install

    pip install -e .

## Usage

    gridreport learn https://example.com --name example
    gridreport render report.md --brand example -o report.pdf

Omit `--brand` to use the bundled generic theme. Override auto-detected
colors/logo with `--primary`/`--secondary`/`--accent`/`--logo` on `learn`,
either to work around a site whose colors couldn't be auto-detected (see the
error message `learn` prints in that case) or to correct a wrong guess.

Templates are saved under `~/.gridreport/templates/<brand>/`.

## Requirements

`pandoc` and `weasyprint` must be installed and on `PATH`. `gridreport render`
prints the exact install command if either is missing.
