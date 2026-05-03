# crawl4ai-plugin — Replit Import Notes

## What This Is
Claude Code plugin providing slash commands that wrap the crawl4ai MCP server.

## Commands
- `/scrape <url>` — single page → clean markdown
- `/crawl <url>` — crawl with options
- `/crawl-site <url>` — crawl entire site
- `/crawl-sitemap <url>` — crawl via sitemap

## MCP Server
Uses Docker: `uysalsadi/crawl4ai-mcp-server:latest` (auto-pulls latest on each run).

**To start:** `docker pull uysalsadi/crawl4ai-mcp-server:latest`

## Status
- crawl4ai Python lib: 0.8.6 (latest as of 2026-05-02)
- MCP server: `:latest` Docker tag — always current
- Commands: verified correct tool names (`crawl4ai-mcp__scrape` etc.)
- No code changes needed — plugin is up to date

## Potential Improvements
- [ ] Add `/extract` command using crawl4ai LLM-based structured extraction
- [ ] Add `/crawl-js` command for JS-heavy pages (uses js_code parameter)
- [ ] Add auth support for protected pages (cookie/session passing)
