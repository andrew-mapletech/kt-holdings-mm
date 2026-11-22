# KT Holdings MM website

Static corporate website for KT Holdings MM (Yangon, Myanmar). No build step.

## Preview

Open `index.html` in a browser, or from this folder run:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Continue with Claude Code

Open this folder in Claude Code. `CLAUDE.md` holds the business facts, the design decisions and the list of open items, so Claude has the full context. Example first prompts:

- "Add the leadership and company history section. Here are the details: ..."
- "Replace the hero photo with my real photos in assets/ and rebalance the overlay."
- "Add a contact form that sends to info@ktholdingsmm.com."

## Structure

- `index.html` page content
- `css/styles.css` styles
- `assets/` logos and photos (`assets/source/` has the untouched originals)
