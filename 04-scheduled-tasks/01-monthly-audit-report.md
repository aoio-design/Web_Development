# Scheduled task 1: monthly audit report

Where: run each month by your Claude Duet routine (see 04-duet-monthly-check-in.md). Plan B: set it up as a Claude Code on the web scheduled task ("More" in the left menu, then "Scheduled"). One repository: your website repository. Schedule: monthly. Model setting: sonnet. Connectors: none.

Prompt to paste (replace the [samples]):

Run the seo-geo-aeo-audit skill on the 03-site/ folder.
Write the result to 06-log/02-audits/YYYY-MM.md, using the year and month of this run (for example 2027-01.md). If an earlier audit is in that folder, compare with it and say what got better and worse. List pages not changed in six months, and the fact on each that I should check.
Do not edit any site file. Do not publish. Do not add facts that are not in 01-project-files/02-fact-sheet.md.

After each run: read the report, choose up to three fixes, and make them in a normal session with your approval. Then run the review gates.
Note: the task reads your repository, not your live site. It does not need your logins.
