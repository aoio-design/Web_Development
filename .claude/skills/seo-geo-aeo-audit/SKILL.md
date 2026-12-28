---
name: seo-geo-aeo-audit
description: Audit every page in 03-site/ for search, answer engine and generative engine readiness. Use when asked to audit, check or review the website. Never edits site files.
---
For each page in 03-site/:
1. Check the title, meta description, one H1, heading order, internal links, image alt text, structured data and page weight.
   - Title: names the service and, for a local business, the area. About 60 characters or fewer.
   - Meta description: about 160 characters or fewer, and promises nothing the page does not say.
   - Headings: one H1, then H2 and H3 in order, no level skipped.
   - Answer paragraph: right under the H1, two or three plain sentences that sum up the page.
   - Structured data: every thing on the page that has a type is marked up (LocalBusiness or Organisation, Service or Product, FAQPage, Article, Person), and it matches the visible text. Flag generic or placeholder markup.
   - Quotable sections: each section makes sense on its own and names the business, area or service instead of only "we". Flag long, hard sentences.
   - Hub and spokes: say which page is the hub for each main topic, and list spoke pages that do not link to their hub.
2. Check that name, address, phone, hours and prices match 01-project-files/02-fact-sheet.md exactly.
3. Check 03-site/sitemap.xml, 03-site/robots.txt and 03-site/favicon.png exist, that every page links the favicon, and that every page except 404.html has a canonical link with its own full https address. Say which are missing. 03-site/llms.txt is optional and has no proven effect: never report it as missing. If it is there, check its facts. If 06-log/04-progress.md shows no web address of the student's own, write "waits for web address" beside the sitemap and the canonical links, not Fix. In robots.txt, list any Disallow rule that names an AI crawler (such as GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot or Google-Extended) and ask if it is on purpose.
4. Check structured data matches the visible text on the page.
5. Freshness: list pages whose content has not changed in six months (use the repository history). Suggest a real fact to check or update. Never change a date only to make a page look new.
Output a table: Page | Item | Pass or Fix | What to change. Worst problems first.
Give each page a score out of 100 with one line of reason. This is your own judgement, not an outside measure. Say so.
Do not change any file in 03-site/. Do not add facts that are not in the fact sheet.
Then add one entry to 06-log/01-maintenance-log.md saying an audit was run and listing the top three problems.
