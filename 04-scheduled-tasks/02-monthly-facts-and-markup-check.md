# Scheduled task 2: monthly facts-and-markup check

Why: answer and generative engines can only quote facts that agree. This task finds pages, prices, hours or markup that no longer match your fact sheet.
Where: run each month by your Claude Duet routine (see 04-duet-monthly-check-in.md). Plan B: set it up as a Claude Code on the web scheduled task ("More" in the left menu, then "Scheduled"). One repository. Schedule: monthly. Model setting: sonnet. Connectors: none.

Prompt to paste (replace the [samples]):

Compare every page in 03-site/ and its structured data with 01-project-files/02-fact-sheet.md.
List every mismatch in [name, address, phone, WhatsApp link, opening hours, prices, services, areas served]. Include the file and the line.
Also list any page whose structured data does not match the visible text, and any claim on a page that is not in the fact sheet.
Write the result to 06-log/02-audits/YYYY-MM-facts.md, using the year and month of this run. Do not edit any site file. Do not publish.

After each run: update 02-fact-sheet.md first if the business changed, then ask Claude to fix the pages in a normal session.
