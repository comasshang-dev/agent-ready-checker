# AI Crawler & Agent-Ready 10-Second Checker

Maintained by **COMAS Global Growth** — Official Website: [https://comasai.com/](https://comasai.com/) | Hotel OTA Commission Calculator: [https://comasai.com/tools/hotel-ota/](https://comasai.com/tools/hotel-ota/).

- **Privacy**: 100% browser-only execution. No HTML or `robots.txt` data is uploaded to any server.
- **Checks Performed**:
  1. `robots.txt` blocks targeting `OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, `Baiduspider`, or `Bytespider`.
  2. Client-side SPA empty shell detection (`<div id="root"></div>`, `<div id="app"></div>`, `<div id="__next"></div>`).
  3. Non-empty `<title>` tag verification.
  4. Native HTML `<table>` structure check for clean data extraction.
  5. Raw HTML payload vs. estimated clean Markdown size for AI Agents.
- **Note**: `llms.txt` and `.md` mirrors help autonomous AI Agents avoid truncating bulky HTML. Google Search states it does not use `llms.txt` for Search or AI Overviews.
