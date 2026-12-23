---
name: review-gates
description: Check the site folder against four review gates and return a Pass or Fix table. Use before publishing or after a change. Never edits files.
---
Gate 1 facts: compare every claim on every page with 02-fact-sheet.md. List claims that are not in it.
Gate 2 design: compare fonts, colours and tone with 03-design.md. Check the first read and the one main action. First-screen test: from the home page's first screen, can a stranger tell what the business sells and where? If the page could belong to any business, mark Fix.
Gate 3 accessibility, mobile and speed (check WCAG 2.2 AA contrast, page structure tags, a skip link, visible keyboard focus, the viewport tag, a 404 page, WebP images with width, height and srcset, lazy loading below the first screen, and image alt text): image alt text, link text, heading order, narrow-screen layout, image sizes, heavy files.
Gate 4 safety and legal: personal data, copied text, invented reviews, unsupported claims, AI images shown as real photos.
If 06-log/04-progress.md shows no web address of the student's own, a missing sitemap or full web address is not a finding. Write "waits for web address".
Output a table: gate, page, finding, Pass or Fix, suggested change. Do not change any file.
