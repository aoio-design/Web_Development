# LATER-google: Connect your site to Google, and to Bing

Handout step 19. The site must be live at the student's own web address. Do not set this up for the practice address.

## Before this step, the student does (outside Claude Code)
Open search.google.com/search-console. Choose "URL prefix", type your full web address and click "Continue". Open the "HTML tag" method and copy the line. Do not click "Verify" yet.

## Ask the student for
The line that starts with <meta name="google-site-verification".

## The step prompt (six parts)
```text
Role: You are my build assistant.
Task: Add my Google verification line to my home page, then help me publish it.
Context: The line is [the line I pasted]. My live address is in 06-log/04-progress.md.
Constraints: Put the line inside the head section of 03-site/index.html. Change nothing else on the page. Never remove this line later. Do not sign in to Google for me.
Output: The change on a draft branch. Then run the "publish my changes" loop.
Check: Check that the live sitemap.xml uses my live address. When the change is online, tell me to click "Verify", then to submit sitemap.xml under "Sitemaps", and to request indexing once for my home page.
```

## After the prompt
When the student says Google has verified the site, add it to the newest row in Section E: Google Search Console, and what it shows. "No data yet" is a real result.

Two extras, only if the student wants them:
- Search Console has a report on how often pages are shown in Google's generative AI results. A new or small site may not see it, or may see nothing yet. That is an AEO number for Section E.
- Bing Webmaster Tools (bing.com/webmasters, free account) can take over a site from Search Console, and has a report on how often Microsoft's AI cites the pages. If you do not know its current screens, say so and look up its help pages.

## Next step
LATER-profile.
