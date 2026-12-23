# LATER-google: Connect your site to Google Search Console

Handout step 17. The site must be live. Best done at the student's own address. They can practise with the GitHub address, and must do it again after a move.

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
When the student says Google has verified the site, add one new row to Section B: Google Search Console, with today's date and what it shows. This is the baseline for Search Console. "No data yet" is a real result.

## Next step
None. Suggest LATER-duet if it is not set up.
