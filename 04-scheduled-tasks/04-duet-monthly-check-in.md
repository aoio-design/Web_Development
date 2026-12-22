# Claude Duet: your monthly audit and check-in

Claude Duet is a Claude app that works in the background and messages you first. It can run a job on a schedule (a routine), start a Claude Code session, and ask you before it does anything important.

In this course, Duet does four jobs once a month:
1. Audit: it starts a Claude Code session on your repository. The session runs prompts 01 and 02 in this folder and writes the reports to 06-log/02-audits.
2. Free tools: it runs your live pages through the Rich Results Test, PageSpeed Insights and the Ahrefs AI Visibility Checker, which need no sign-in, and answers your five customer questions itself.
3. Competitors: it looks at the two local competitor sites you name and notes anything new. Ideas only, never their words.
4. Check-in: it sends you the top three problems in plain words, the tool results, what changed on the competitors' sites, and asks for the results only you can get: Search Console and your test in ChatGPT, Gemini and Perplexity.

You stay in charge. Duet never publishes, never merges and never signs in to your accounts. You make the fixes, merge them and upload by hand, as before.

## Set it up once (handout 1, step 20)
Your site must be live first. The free tools need its web address.
Paste master prompt H1-20 from 05-docs/02-master-prompts.md into Claude Duet. Replace the [samples]. Read the routine it shows you, then say "save".

## Each month (handout 2, "Your monthly routine")
1. Read Duet's check-in message and the report files it names.
2. Do the checks only you can do, because they need your sign-in: Search Console, and your five-question test in ChatGPT, Gemini and Perplexity.
3. Reply to Duet with master prompt H2-M. It drafts your three fixes.
4. Make each fix with your approval, run the review gates, merge, download and upload by hand.
5. Add an entry to 06-log/01-maintenance-log.md.

## When Duet asks before acting
Duet may show a card asking you to allow an action. Read it first. Allow actions that read your repository or write a report or a draft branch. Refuse anything that publishes, merges, pays, signs in for you or messages another person.

## Plan B
If Duet cannot start a Claude Code session on your repository, or your plan does not include Duet:
- Set up 01-monthly-audit-report.md as a Claude Code scheduled task (instructions are in that file). In Claude Code on the web, open "More" in the left menu, then "Scheduled".
- Run the three free tools and the five-question test yourself each month, as in handout 2.
- If you have Duet, use master prompt H1-20b for a monthly reminder and check-in only.
- If you do not have Duet, set a monthly calendar reminder instead.

## Allowance
Duet's background work uses your Claude plan allowance. If you only use Duet for your website, you can turn off its other background features, such as the morning brief, in its settings.
