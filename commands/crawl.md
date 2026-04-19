# /crawl

Multi-page breadth-first crawl starting from a seed URL.

**Usage:** `/crawl <url> [max_pages] [max_depth]`

Defaults: max_pages=10, max_depth=2, same_domain_only=true, adaptive=true.

Uses `crawl4ai-mcp__crawl`. Results are returned inline unless max_pages > 20 (auto-saves to /tmp/crawl4ai-crawls/).

**Example:** `/crawl https://nextjs.org/docs 20 2`
