---
name: update-business-fact
description: Change one business fact (price, hours, address, phone, service) everywhere it appears. Use when the owner says a fact has changed.
---
1. Ask which fact changed, the old value and the new value. Do not guess.
2. Update 01-project-files/02-fact-sheet.md first. Show the change and wait for approval.
3. Search every file in 03-site/ for the old value. List each file and line.
4. After approval, change each one. Change nothing else.
5. Check that structured data on those pages matches the new value.
6. Add one entry to 06-log/01-maintenance-log.md: date, what changed, why, files touched.
7. Write the pages to upload again in 07-outgoing/upload-list-YYYY-MM-DD.md, and tell the owner.
