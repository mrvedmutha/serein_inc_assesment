# Preview the landing page in Chrome

Open `serein-landing.html` directly in Chrome via the `file://` protocol — exactly how the assignment will be evaluated.

```bash
open -a "Google Chrome" "/Users/wingsdino/Documents/Course/serein/serein-landing.html"
```

Then take a full-page screenshot using the chrome-devtools MCP to capture the current state:
1. Use `mcp__chrome-devtools__list_pages` to find the tab
2. Use `mcp__chrome-devtools__take_screenshot` with `fullPage: true` to capture it
3. Save to `assets/preview-latest.png`
4. Read and display the screenshot so the user can review visually

Report any console errors seen via `mcp__chrome-devtools__list_console_messages`.
