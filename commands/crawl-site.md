# /crawl-site

Comprehensive full-site crawl with persistence to disk.

**Usage:** `/crawl-site <url> [max_pages]`

Always saves output to /tmp/crawl4ai-crawls/. Best for indexing documentation sites.
Defaults: max_pages=200, max_depth=2.

Uses `crawl4ai-mcp__crawl_site`.

**Example:** `/crawl-site https://supabase.com/docs`
