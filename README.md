# Shotmint Agent Skill (Deterministic MCP & REST Tools)

Give **Claude Code, Cursor, VS Code, Windsurf, Antigravity, Codex, OpenClaw, and n8n** **deterministic tools** on one pay-as-you-go API key — **a free key with a monthly allowance (no signup, no card)**, then **one-time prepaid packs with never-expiring credits** ([current prices](https://shotmint.creasework.com/pricing)).

## One-Line Remote MCP Setup
- **Streamable HTTP MCP URL:** `https://shotmint.creasework.com/mcp`
- **Official MCP Registry:** `com.creasework.shotmint/shotmint`
- **Direct Skill File:** `https://shotmint.creasework.com/skill.md`
- **A2A Agent Card:** `https://shotmint.creasework.com/.well-known/agent.json`

### Claude Code
```bash
claude mcp add --transport http shotmint https://shotmint.creasework.com/mcp
```

### Cursor / VS Code / Windsurf (`mcp-config.json`)
```json
{
  "mcpServers": {
    "shotmint": {
      "type": "http",
      "url": "https://shotmint.creasework.com/mcp"
    }
  }
}
```

### Install as an Agent Skill
Copy `SKILL.md` into `.agents/skills/shotmint/SKILL.md` (or `~/.claude/skills/shotmint/SKILL.md`), or fetch directly:
```bash
curl -s https://shotmint.creasework.com/skill.md -o SKILL.md
```

## What’s Included (Zero AI Markup)
- **Web Capture & Firecrawl-style Crawling:** Screenshots, site mapping (`/v1/map`), Chromium structured scrape (`/v1/scrape`: GFM Markdown + HTML tables→JSON + JSON-LD + CSS selectors), multi-page crawl (`/v1/crawl`), free site checks (`/v1/check`).
- **PDF Templates, Toolkit, AcroForms, OCR & Office→PDF:** Handlebars PDF templates, PDF merge/split/compress/rotate, free AcroForm inspect + JSON fill, Tesseract 5 OCR (`eng`/`fra`, up to 50 MB), LibreOffice DOCX/XLSX/PPTX→PDF.
- **Excel (`.xlsx`) & Word (`.docx`) Data:** Multi-tab `.xlsx` with native `=SUM()` formulas, `.xlsx`/`.csv` → JSON & Markdown, Markdown → styled editable `.docx`, `.docx` → Markdown.
- **Visuals, Charts, Diagrams, Brand Kits & Slides:** dynamic image templates + Figma SVG import + signed `/i/` URLs, Chart.js v4 + Image-Charts compat + signed `/c/` URLs, live Chromium Brand Kit extraction (`/v1/brand`), Mermaid v11 & GraphViz DOT + signed `/d/` URLs, native editable `.pptx` & LinkedIn 4:5 carousel PDFs.
- **Frontend QA Audit, Visual Diff & Media:** Desktop 1280px + mobile 390px Chromium QA audit (`/v1/audit`), pixel-by-pixel magenta visual diff (`/v1/diff`), FFmpeg 3×3 video storyboards & GIFs (`/v1/video/storyboard`), image resize/PII redaction/WebP, styled QR (Wi-Fi/vCard/SEPA EPC) & 1D/2D barcodes.
- **Agent Inboxes & Cron Watchdogs:** Programmable agent inboxes + RFC 5322/OTP/magic-link parser + long-poll `wait_for_email`, dead-man-switch cron watchdogs (`/ping/:id` + live SVG badges + alert webhooks) and `/wh/:id` webhook capture/relay bins + `wait_for_webhook`.

## Links
- Live Docs: https://shotmint.creasework.com/docs
- MCP Setup & Tool List: https://shotmint.creasework.com/mcp-server
- OpenAPI 3.1: https://shotmint.creasework.com/openapi.json · `llms.txt`: https://shotmint.creasework.com/llms.txt
- SDKs (zero dependencies): https://shotmint.creasework.com/sdk
