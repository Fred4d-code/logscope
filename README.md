# logscope

Web tool to filter and summarize log files. Paste a log or open a file, filter by level or keyword, and see a summary of the most frequent errors.

**Live demo:** https://fred4d-code.github.io/logscope/

## Features

- Filter by minimum level (DEBUG to CRITICAL)
- Regex search, case-insensitive
- Summary: total lines, count per level, top 5 errors
- Runs entirely in the browser. Your logs are never uploaded.

## Supported format

`2026-12-14 10:01:00 ERROR Database timeout`

The level can be wrapped in brackets, for example `[WARN]`.

## Tech

Single-file HTML, CSS, and vanilla JavaScript. No dependencies, no build step. Hosted on GitHub Pages.
