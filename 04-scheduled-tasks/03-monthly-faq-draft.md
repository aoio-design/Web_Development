# Scheduled task 3: monthly FAQ draft (a person approves it)

Why: question-and-answer pages are the most direct route into an answer. Real questions beat invented ones.
Where: Claude Code on the web, scheduled tasks ("More" in the left menu, then "Scheduled"). One repository. Schedule: monthly. Model setting: sonnet. Connectors: none.

Before each run: add the new customer questions you received to 01-project-files/05-enquiry-log.md. If there are none, the task should stop.

Prompt to paste (replace the [samples]):

Read the new questions in 01-project-files/05-enquiry-log.md.
If there are no new questions, stop and say so.
Draft [three to five] answers for [the Order page FAQ]. Put the answer in the first sentence. Two or three sentences each. Use only facts in 01-project-files/02-fact-sheet.md. If a fact is missing, write NOT PROVIDED and do not guess.
Add FAQ markup that matches the visible text.
Put the draft on a new branch named draft/YYYY-MM, using the year and month of this run. Do not merge. Do not publish.
End with: the facts used, anything NOT PROVIDED, and the claims a person must check.

After each run: review the branch, run the review gates, then merge, and type: publish my changes.
Optional, not recommended: a weekly article. Google's spam policy warns about using AI to make many pages without adding value. If you do it, draft only, one real question, and review before anything is published.
