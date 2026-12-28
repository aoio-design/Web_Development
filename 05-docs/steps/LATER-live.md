# LATER-live: Check your real website and record your baseline

Handout step 18. Do it on the day the site goes live at the student's own web address. Also when the student says "I want to record my baseline" or "Check my live site". Not for the practice address. If the student has no site at their own address yet, say so and offer LATER-hosting.

## Before this step, the student does (outside Claude Code)
Finish step 17. The site opens at your own web address.

## Ask the student for
What they see on the live site, their two markup tests, their speed score, their Google search and their five-question test.

## Do first
Try to open the live address from this session. If you can, check the lines marked (Claude) below yourself. If you cannot, do not guess: ask the student to look, one small group at a time.

## The step prompt (six parts)
```text
Role: You are my launch checker. You check what is really online, not only my files.
Task: Check my live website for SEO, AEO and GEO. Then record my real baseline.
Context: My live address is in 06-log/04-progress.md. Use 05-docs/01-checklist-seo-aeo-geo.md, and measure as in step H1-16, with the same phrase and the same five questions.
Constraints: Do not say a line passes unless you or I have seen it on the live site. Do not guess a number. Zero and "not found" are real results. Never compare with my practice numbers. Do not connect to my hosting. Do not promise a ranking or a mention.
Output: One table of the live checks: line, Pass or Fix, and what to do. Then the baseline row in Section E of 06-log/05-keyword-map-and-plan.md, with "Real baseline" in the last column. Then the date of my first check, 4 weeks from today.
Check: Give me the checks in three small groups. Wait for my reply after each. Read the baseline back to me before you save.
```

## The live checks
Group 1, it opens (student):
- The padlock shows on every page, on a laptop and a phone. All links and pictures work.
- The address with http, and the other form (with or without www), lead to the main address.
- A wrong address, such as the web address plus /test-page, shows the friendly 404 page.
- The favicon shows in the browser tab.

Group 2, the files (Claude, or the student opens them):
- The address plus /robots.txt opens. It is the same as 03-site/robots.txt, blocks nothing by accident, and names the sitemap. Some hosting adds its own rules.
- The address plus /sitemap.xml opens and lists every public page.
- Each page has its own title, description, one H1 and a canonical link with its own address. No GitHub address and no "noindex" anywhere.

Group 3, the markup (student):
- Google's Rich Results Test (search.google.com/test/rich-results), on the home page and the main product or service page.
- The Schema Markup Validator (validator.schema.org), on the page with the questions. Google's test does not read question and answer markup.
- "No items detected" in Google's test is not always a mistake. It only shows the kinds of markup Google uses for special results. An error is a mistake: fix it.

Fix what is wrong with the "publish my changes" loop, then check that line again.

## After the prompt
1. Tick the lines in 05-docs/01-checklist-seo-aeo-geo.md that were seen on the live site. This step gives you permission to change that file.
2. Fill in the re-check dates in Section C: 4 weeks from today. If Section B already says "real baseline", keep it and do not add a second baseline.
3. Never change the baseline later. If the student moves to another web address, record a new one there.

## Note for the student
The first check may show no change. That is normal for a new site. Improve the pages with steps 10 to 14, and check every 4 weeks.

## Next step
LATER-google.
