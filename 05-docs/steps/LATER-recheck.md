# LATER-recheck: Record your real baseline, then check again every 4 weeks

Handout step 19. Only for a site that is live at the student's own web address. The practice address is not tracked after class. If the student has no site at their own address yet, say so and offer LATER-hosting.

## The first time
The student says "I want to record my baseline", or has just moved to their own address. Measure as in H1-16, at their own address. Write the row in Section E with "Real baseline" in the last column. Then fill in the re-check dates in Section C: 4 weeks from today. If Section B already says "real baseline", skip this part and use Section B.

## Every 4 weeks after that
Run the step prompt below. Count from the date of the real baseline.

## Before this step, the student does (outside Claude Code)
Search Google for the same phrase and ask the same five questions, and test your address at pagespeed.web.dev, as in handout step 16. If you use Search Console, open "Pages", then "Performance", and take a screenshot of each.

## Ask the student for
The new results and their dates.

## The step prompt (six parts)
```text
Role: You are helping me record my website results honestly.
Task: Add this check to 06-log/05-keyword-map-and-plan.md.
Context: My real baseline is the first row of Section E, or Section B if it is labelled "real baseline". My later checks go in Section E. The changes I made, with dates, are in 06-log/01-maintenance-log.md.
Constraints: Add one new dated row to Section E. Never change the baseline. Never compare with practice numbers. Use the same phrase, questions and tools as the baseline, or say what is different. Do not claim my changes caused any result, and do not judge from one check alone. Write "no change yet" where the numbers are the same. Do not guess a missing number.
Output: The new row in Section E, and one plain line for each number: up, down or no change since the baseline. In Section C, mark each action that is live as done, with its date. Leave the others as planned, with a new re-check date, 4 weeks from today.
Check: Ask me for any number that is missing. Read the finished rows back to me before you save.
```

## Next step
None. Offer: publish my changes.
