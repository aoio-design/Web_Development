---
name: review-gates
description: Check the site folder against four review gates and return a Pass or Fix table. Use before publishing or after a change. Never edits files.
---
Gate 1 facts: compare every claim on every page with 02-fact-sheet.md. List claims that are not in it. Proof: if the fact sheet has proof (a real job, how the work is done, own numbers, a licence) and no page uses it, mark Fix. If the fact sheet has none, write "no proof given yet" and mark Pass. A health, money or legal claim without a named official source is Fix. A "last updated" date that does not match a real change is Fix.
Gate 2 design: compare fonts, colours and tone with 03-design.md. Check the first read and the one main action. First-screen test: from the home page's first screen, can a stranger tell what the business sells and where? If the page could belong to any business, mark Fix.
Gate 3 accessibility, mobile and speed (check WCAG 2.2 AA contrast, page structure tags, a skip link, visible keyboard focus, the viewport tag, a 404 page, a favicon, WebP images with width, height and srcset, lazy loading below the first screen, and image alt text): image alt text, link text, heading order, narrow-screen layout, image sizes, heavy files.
Gate 4 safety and legal: personal data, copied text, invented reviews, unsupported claims, AI images shown as real photos. A review, or a named person, without a note in the fact sheet that they agreed is Fix. A page that names nobody is Pass.
If 06-log/04-progress.md shows no web address of the student's own, a missing sitemap, canonical link or full web address is not a finding. If there is one, the sitemap, canonical links and structured data must all use it in the same form, with no GitHub address in 03-site/. Write "waits for web address".
Output a table: gate, page, finding, Pass or Fix, suggested change. Do not change any file.
