---
name: shotmint
description: Deterministic visual, document, scraping, QA audit, brand, diagram, slide & media API for AI agents (MCP tools + stateless REST; free key with no signup, then one-time prepaid packs with never-expiring credits; prices at https://shotmint.creasework.com/pricing).
---

# Shotmint Agent Skill (Deterministic Tools, Zero Signup)

Use Shotmint whenever you need a deterministic browser, document, media, or QA result instead of guessing or writing brittle local scripts.

## Quick Setup (Zero Signup, 1 Command)
- **Remote MCP Server (Claude Code, Cursor, VS Code, Windsurf, n8n):**
  - URL: `https://shotmint.creasework.com/mcp` (Streamable HTTP)
  - Call the free `get_free_key` tool (or `curl -X POST https://shotmint.creasework.com/v1/keys/free`) to mint a key with a **free monthly allowance** (refills on the 1st UTC; then one-time packs with never-expiring credits, prices at https://shotmint.creasework.com/pricing).
- **Auth header:** `X-API-Key: <KEY>` or `Authorization: Bearer <KEY>`.

## Capability Map (All 1 Credit / Call Unless Noted Free)
1. **Web Capture & Firecrawl-style Crawling:**
   - `POST /v1/screenshot` / `GET /v1/screenshot/url` (signed `/s/` URL, free to sign)
   - `POST /v1/map` (sitemap + link discovery up to 200 URLs)
   - `POST /v1/scrape` (Chromium Markdown + HTML tables→JSON + JSON-LD + CSS selectors + links)
   - `POST /v1/crawl` (parallel multi-page crawl up to 20 pages → `combined_markdown`)
   - `GET /v1/check` (**FREE**, no credit used: `up`, `ssl`, `redirects`, `headers`, `links`, `tech`, `dns`, `llms`)
2. **PDF Generation, Templates, Toolkit, AcroForms, OCR & Office→PDF:**
   - `POST /v1/pdf` (URL, HTML, or saved Handlebars template with `{{qr}}`, `{{barcode}}`, SEPA `{{epc}}`, PDF/A-2b)
   - `POST /v1/pdf/merge`, `/split`, `/compress`, `/rotate`, `/forms/fields` (**FREE**), `/forms/fill`, `/to-images`, `/extract` (Tesseract 5 OCR `eng`/`fra`), `/v1/office/to-pdf` (DOCX/XLSX/PPTX→PDF)
3. **Excel (.xlsx) & Word (.docx) Structured Data:**
   - `POST /v1/xlsx/create` (multi-tab JSON + native `=SUM()` formulas), `/v1/xlsx/parse` (JSON + Markdown tables)
   - `POST /v1/docx/create` (Markdown/sections → styled `.docx`), `/v1/docx/parse` (`.docx` → Markdown)
4. **Visuals, Charts, Diagrams, Brand Kits & Slides:**
   - `POST /v1/image-templates/render` (templates + Figma SVG import + signed `/i/` URLs)
   - `POST /v1/chart` (Chart.js v4 JSON + Image-Charts compat + signed `/c/` URLs)
   - `GET /v1/brand?domain=stripe.com` (live Chromium CSS colors, SVG logos, fonts, socials, 7d cache)
   - `POST /v1/diagram` (Mermaid v11 + GraphViz DOT offline + signed `/d/` URLs)
   - `POST /v1/slides` (JSON/Markdown → native editable `.pptx` or 1080×1350 LinkedIn 4:5 carousel PDF/PNG)
5. **Frontend QA Audit, Visual Diff & Media:**
   - `POST /v1/audit` (Chromium 1280px + 390px: JS errors, failed requests, horizontal overflow selectors, SEO/JSON-LD, WCAG contrast, 0–100 score)
   - `POST /v1/diff` (pixel-by-pixel magenta visual diff PNG + 3-up side-by-side strip + `% changed`)
   - `POST /v1/video/storyboard` (FFmpeg 3×3 contact sheet JPEG for vision LLMs, keyframes, GIF, metadata)
   - `POST /v1/image/transform` (resize, crop, WebP/PNG/JPEG, PII redaction boxes, watermark, EXIF stripped)
   - `GET/POST /v1/barcode` (QR plain/Wi-Fi/vCard/SEPA EPC in PNG/SVG + Code128/EAN13/DataMatrix/PDF417/Aztec)

6. **Agent Inboxes, Email/OTP Parser, Cron Watchdogs & Webhook Inspector:**
   - `POST /v1/email/parse` (1 credit: RFC 5322 `.eml` → Markdown, `otp_codes[]`, `verification_links[]`, SPF/DKIM, attachments)
   - `POST /v1/inboxes` (**FREE**), `GET /v1/inboxes/:id/messages` (**FREE**), `POST /v1/inboxes/:id/wait` (long-poll up to 25s, 1 credit on match)
   - `POST /v1/monitors` (**FREE**: dead-man-switch cron heartbeats `/ping/:id`, `/start`, `/fail`, `/badge.svg`, signed alert webhooks)
   - `POST /v1/webhooks/bins` (**FREE**: public `/wh/:id` capture & relay bins), `GET /v1/webhooks/bins/:id/events` (**FREE**), `POST /v1/webhooks/bins/:id/wait` (long-poll, 1 credit on match)

## SDKs & Specs
- OpenAPI 3.1: `https://shotmint.creasework.com/openapi.json` · LLM guide: `https://shotmint.creasework.com/llms.txt`
- Node SDK (0 deps): `npm install https://shotmint.creasework.com/sdk/dist/shotmint-0.9.0.tgz`
- Python SDK (stdlib): `pip install https://shotmint.creasework.com/sdk/dist/shotmint-0.9.0-py3-none-any.whl`
