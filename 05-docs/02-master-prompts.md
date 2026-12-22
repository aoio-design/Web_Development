# Master prompts

Handout 1 uses one start prompt (H1-START). Claude runs the other Handout 1 step prompts for you from 05-docs/steps. Handout 2 steps still have one master prompt each here, starting with H2.

## How to use a master prompt

1. Find the prompt with the same number as your handout step.
2. Click the copy button at the top right of the grey box (on GitHub), or select the text and copy it.
3. Paste it into a text note first. Replace every word in [square brackets] with your own details, and delete the brackets.
4. Paste the finished prompt where the heading says: Claude Code, Gemini, ChatGPT, a Claude chat or Claude Duet.

Words in [square brackets] are samples for Mei's Bakes, a small home bakery. Replace each one with your own details and delete the brackets.

Every master prompt has the same six parts. You will meet them again in your written assessment.

- Role: who Claude should act as
- Task: the one job to do
- Context: what Claude needs to know that is not in the files
- Constraints: what must not happen
- Output: what you want back
- Check: how Claude should stop and check with you

You do not need to type CLAUDE.md rules into each prompt. Claude Code reads CLAUDE.md at the start of every session.

---

# Handout 1: set up and build

In Handout 1 you paste only one prompt into Claude Code: H1-START. Claude reads the step prompts in 05-docs/steps and runs them for you. You can open those files to see each prompt and its six parts.

A few steps happen in other tools (ChatGPT or Gemini, and Claude Duet), so you paste those prompts yourself. Claude fills them in from your files, shows them in its reply and saves a copy in 07-outgoing/prompts. The sample versions are below.

## H1-START: Start or continue your course
Paste in: Claude Code, at the start of every session.

```text
Role: You are my course guide and build assistant for my website project.
Task: Use the course-guide skill. Tell me which step I am at and guide me through it.
Context: My progress is in 06-log/04-progress.md and my last handoff notes are in 06-log/03-session-notes.md.
Constraints: One step at a time. Ask me one question at a time. Use only facts from my files and my answers. Follow every rule in CLAUDE.md.
Output: The step I am at, what I must have done first, and what to have ready. Then the first question.
Check: Wait for my answer before you change any file.
```

## H1-12a: Make your hero image
Paste in: free ChatGPT or Gemini.

```text
Role: You are a photographer and illustrator for a small business.
Task: Create one image for [Mei's Bakes].
Context: It is [the top image on the home page]. Subject: [a loaf of sourdough on a wooden counter next to a tray of kueh, morning light]. Style from my design file: [warm and natural, deep green and cream, soft side light].
Constraints: [Wide, 16 by 9], with clear empty space on the [left] for text. No text in the image. No logos. No people's faces. Keep the background simple so it can be split into layers.
Output: One image. Then wait for my feedback.
Check: When I ask for changes, change one thing at a time and keep the same style.
```

Save it as [hero-bread.png]. Add a row to 02-media/01-shot-list.md with the prompt you used.

## H1-12b: Split the image into layers
Paste in: Gemini. Attach the image.

```text
Role: You are an image editor.
Task: Split this image into [three] separate images: the background, the middle layer and the front layer.
Context: It is the hero image for [Mei's Bakes]. Background: [the wall and the window]. Middle: [the loaf of bread]. Front: [the tray of kueh at the bottom edge].
Constraints: Each image holds only its own layer. Keep the same size and position. Keep clean edges. Do not add or change anything.
Output: [Three] separate images, each [see-through around the edges if you can, or on a plain white background].
Check: Tell me if you cannot make clean edges.
```

Save them as [hero-back.png, hero-mid.png, hero-front.png] and upload them to 00-incoming on GitHub.

## H1-20: Set up your monthly audit and check-in with Claude Duet
Paste in: Claude Duet. Use the same Claude account as Claude Code.

```text
Role: You are my website check-in assistant for [Mei's Bakes].
Task: Set up a routine that runs on [the first Monday of every month at 9 am Singapore time].
Context: Each time it runs:
1. Start a Claude Code session on my GitHub repository [meis-bakes-website]. In that session, follow 04-scheduled-tasks/01-monthly-audit-report.md and 04-scheduled-tasks/02-monthly-facts-and-markup-check.md exactly. Name each report with the month it runs.
2. In your own browser, run my live pages through three free tools that need no sign-in: Google's Rich Results Test on [https://www.meis-bakes.example and https://www.meis-bakes.example/faq], PageSpeed Insights (mobile view) on [https://www.meis-bakes.example], and the Ahrefs AI Visibility Checker for my brand name [Mei's Bakes]. Write down the errors, the top three speed problems and the total mentions.
3. Answer my five customer questions yourself, without searching my site first: [Where can I pre-order sourdough in Tiong Bahru? | Who delivers kueh boxes in central Singapore? | ...]. Say whether you named my business.
4. Look at my two competitors' sites: [https://competitor-one.example and https://competitor-two.example]. Note anything new they added this month, such as a page, an FAQ or an offer. Take ideas only. Never copy their words.
5. Send me a short check-in: the top three problems on my site in plain words, any facts that no longer match my fact sheet, the tool results, your five-question result, what changed on the competitors' sites, and the names of the new report files.
6. Ask me for the results only I can get: my Search Console numbers, my five-question test in ChatGPT, Gemini and Perplexity, and new customer questions.
7. If I have not replied in [three days], remind me once.
Constraints: Never publish. Never merge. Never sign in to my hosting, Google Search Console or any other account for me. If a site asks you to sign in or to prove you are not a robot, stop and tell me which tool. Never message anyone except me. Do not change any file in 03-site/. Never put customer names or phone numbers in my repository.
Output: The routine you set: its schedule and its steps, in plain words.
Check: Show me the routine before you save it. After I say "save", run it once now so I can see it work.
```

## H1-20b: Plan B, reminder only (if Duet cannot start a session on your repository)
Paste in: Claude Duet. Use it with the Claude Code scheduled task in 04-scheduled-tasks/01-monthly-audit-report.md.

```text
Role: You are my website check-in assistant for [Mei's Bakes].
Task: Set up a routine that runs on [the first Monday of every month at 9 am Singapore time].
Context: My Claude Code scheduled task writes a monthly audit report to 06-log/02-audits in my repository [meis-bakes-website]. Each time this routine runs, remind me to read that report, and ask me for this month's results: new customer questions, my Search Console numbers, and my five-question AI test. If I have not replied in [three days], remind me once.
Constraints: Never publish. Never merge. Never sign in to any account for me. Never message anyone except me.
Output: The routine you set: its schedule and its steps, in plain words.
Check: Show me the routine before you save it.
```

---

# Handout 2: measure and improve

## H2-2: Add the Google verification tag
Paste in: Claude Code. Paste the line you copied from Search Console where it says [paste].

```text
Role: You are my build assistant.
Task: Add this Google verification tag inside the head section of 03-site/index.html: [paste the line from Search Console].
Context: Google Search Console needs it to prove the site is mine.
Constraints: Do not change anything else. Never remove this tag later.
Output: The file you changed and the line you added.
Check: Show me the change before you save it.
```

## H2-7: Fix a Rich Results Test message
Paste in: Claude Code.

```text
Role: You are a structured data checker.
Task: The Rich Results Test shows this message for [03-site/faq.html]: [paste the exact message]. Explain it in plain words and fix it.
Context: Markup must match what visitors can see on the page.
Constraints: Use only facts in 01-project-files/02-fact-sheet.md. Do not mark up anything that is not on the page. Change only that page.
Output: One line on what was wrong, the fix, and the file changed.
Check: Show me the change first and wait for my go ahead.
```

## H2-11: Choose what to fix first
Paste in: Claude Code.

```text
Role: You are an SEO, AEO and GEO reviewer for a small business website.
Task: Use the seo-geo-aeo-audit skill on 03-site/. Then help me choose the three fixes that matter most.
Context: What the outside tools showed this month: Search Console [pages in Google, top three searches]. Rich Results Test [errors and warnings]. Ahrefs AI Visibility Checker [total mentions]. My five-question AI test [how many named my business].
Constraints: Do not change any file. Do not promise rankings or AI mentions.
Output: The audit table, worst problems first. Then a plan table of three actions: page, change, which finding it answers, how I will measure it, and a re-check date [30 days from today].
Check: Ask me if any finding is unclear.
```

## H2-12: SEO: check titles, descriptions and headings
Paste in: Claude Code.

```text
Role: You are an SEO editor for a small business website.
Task: Check every page in 03-site/ against my keyword map: [Home: sourdough pre-order Singapore | Menu: kueh delivery Tiong Bahru | Order: birthday cake pre-order].
Context: For a local business, each title names the service and the area, for example [Sourdough pre-order in Tiong Bahru | Mei's Bakes]. Each page has one H1, then H2 and H3 in order. The meta description must only promise what the page really says. Every main page links to the next step: [WhatsApp order].
Constraints: Do not change anything yet. Write for a person first. Do not stuff the phrase into every sentence. Use only facts in the fact sheet.
Output: A table: page, title, meta description, H1, heading order OK (yes or no), phrase found (yes or no), description matches page (yes or no), suggested change. Then list any page with no links to other pages, and say whether 03-site/sitemap.xml and 03-site/robots.txt are up to date.
Check: Wait for me to say which rows to change. Then change only those.
```

## H2-13: Full structured data on every page
Paste in: Claude Code.

```text
Role: You are a structured data specialist.
Task: Check every page in 03-site/ and add the right structured data for everything on it that has a type.
Context: Use LocalBusiness or Organisation on the home page, Service or Product on service pages, FAQPage on FAQ sections, Article on articles, and Person for [the owner, Mei Tan] on the About page.
Constraints: Mark up only what visitors can see on that page. Use only facts in 01-project-files/02-fact-sheet.md. No generic placeholder markup. Add Person markup only for people who are named on the page and agreed to be.
Output: A table: page, types already there, types added, facts used. Then the files changed.
Check: Make a plan first and wait for my go ahead. Afterwards, tell me which pages to test in the Rich Results Test.
```

## H2-14: AEO: write answers that can be quoted
Paste in: Claude Code.

```text
Role: You are an answer writer for a small business website.
Task: Write the FAQ page from my real customer questions in 01-project-files/05-enquiry-log.md. Then check every page has an answer paragraph right under the H1.
Context: Answer engines quote short, direct answers. The FAQ page is [03-site/faq.html]. An answer paragraph is two or three plain sentences that say what the page is about, who it is for and the key facts.
Constraints: On the FAQ page, the answer is the first sentence under each question heading. Each answer and each section must make sense on its own, if it is read without the rest of the page. Name the business, the area and the service instead of "we" or "it". One idea per sentence. If a sentence needs two reads, make it simpler. Use only facts in 01-project-files/02-fact-sheet.md. Write NOT PROVIDED where a fact is missing. Add FAQ markup that matches the visible text word for word.
Output: The FAQ page, a list of pages with a new or changed answer paragraph, and the files you changed.
Check: Make a plan first and wait for my go ahead.
```

## H2-15: Plan a hub page and its spokes
Paste in: Claude Code.

```text
Role: You are a website planner for a small business.
Task: Plan one hub page for my main topic, [birthday cakes in Singapore], and up to [three] spoke pages around it.
Context: AI tools split one customer question into many smaller searches, so cover the whole topic, not one phrase. The hub page is the one page a customer needs on this topic: what it is, prices from the fact sheet, how to order, photos and the main questions. Each spoke page answers one narrower real question from 01-project-files/05-enquiry-log.md, such as [eggless birthday cakes], and links back to the hub. The hub links to every spoke.
Constraints: Plan only. Do not build anything yet. Only suggest a spoke page for a real customer question that the hub cannot answer well in one section. No thin pages made just to target a phrase. Use only facts in the fact sheet.
Output: A table: page, the question it answers, what goes on it, which page it links to. Then say which existing page should become the hub.
Check: Wait for me to choose. Then build one page at a time on a draft branch.
```

## H2-16: GEO: make your business clear and consistent
Paste in: Claude Code.

```text
Role: You are helping AI tools understand my business correctly.
Task: Rewrite the About page so it says plainly who we are, where we are and what we do. Add Organisation or LocalBusiness markup that matches the page.
Context: Real credentials I can show: [since 2021, food hygiene licence]. My facts must be the same on my site, my Google Business Profile, my social pages and any directory.
Constraints: Use only facts in 01-project-files/02-fact-sheet.md. No "best" or "leading". No invented awards, reviews or numbers.
Output: The new About page, the markup, and a short list of my name, address, phone, hours and price range exactly as the site shows them, so I can check other sites match. Then a list of places where my business could be named, in three groups: 1. directories, review sites and local or industry guides; 2. forums and community groups where people ask questions I can answer; 3. my own social pages. For each, say what to check or post.
Never suggest fake reviews, paying for reviews, posting the same message in many places, or hiding that I own the business.
Check: Make a plan first and wait for my go ahead.
```

## H2-17: Compare your page with two local competitors
Paste in: a Claude chat (claude.ai), which can read public web pages. Your Claude Duet check-in also looks at these sites each month.

```text
Role: You are a fair-minded competitor analyst for a small business.
Task: Compare my page [https://www.meis-bakes.example/order] with these two local competitors: [https://competitor-one.example/cakes] and [https://competitor-two.example/order].
Context: My business is [a home bakery in Tiong Bahru that takes pre-orders on WhatsApp].
Constraints: Look only at what is public on those pages. Take ideas, never their words or images. Do not guess their traffic, rankings or sales.
Output: A table for the three pages: title, H1, answer paragraph (yes or no), FAQ (yes or no), structured data you can see, photos, reviews shown, clear next step. Then three things they do better, three things I do better, and two ideas I could add that neither of them has.
Check: Say which items you could not see.
```

## H2-18: Speed check with Lighthouse
Paste in: Claude Code. First run your live page in PageSpeed Insights (it uses Lighthouse), on the mobile view.

```text
Role: You are a web performance fixer for a small static website.
Task: PageSpeed Insights shows these top problems for [my home page]: [paste the top three problems and their notes]. Fix the largest one first.
Context: The site is plain HTML, CSS and a little JavaScript in 03-site/.
Constraints: Do not change the design or the text. Do not add any library or tool. Do not chase a perfect score. Keep images WebP with width and height, and never lazy-load the hero image.
Output: What causes each problem in plain words, the fix for the largest one, and the files changed.
Check: Make a plan first and wait for my go ahead. Remind me to merge, upload and test again.
```

## H2-19: Record your results
Paste in: Claude Code.

```text
Role: You are helping me record my website results honestly.
Task: Help me fill the After column of my baseline table.
Context: Before numbers: [paste]. After numbers: [paste]. The changes I made, with dates, are in 06-log/01-maintenance-log.md.
Constraints: Do not claim my changes caused any result. Write "no change yet" where the numbers are the same. Do not guess a missing number.
Output: The filled-in table, and one line per row on what to watch next month.
Check: Ask me for any number that is missing.
```

## H2-M: Reply to your monthly Claude Duet check-in
Paste in: Claude Duet, as your reply to the monthly check-in.

```text
Role: You are my website check-in assistant.
Task: Here are this month's results. Draft my three fixes for this month.
Context: Use the tool results from your check-in. My results: Search Console [pages in Google, clicks, top three searches]. My five-question test in ChatGPT, Gemini and Perplexity [how many named my business]. New customer questions: [paste, without names or phone numbers]. How new customers heard about us this month: [for example 3 from Google, 1 from ChatGPT, 2 from friends].
Constraints: Do not start any fix yet. Never publish. Never merge. Leave out customer names and phone numbers.
Output: A plan table of three fixes: page, change, which master prompt in 05-docs/02-master-prompts.md to use, how I will measure it, and a re-check date.
Check: Ask me which fix to start. When I say "go", start a Claude Code session on my repository [meis-bakes-website] for that one fix, on a new branch. Tell me when it needs my review.
```

---

# Later: small changes

## Change a fact
Paste in: Claude Code.

```text
Use the update-business-fact skill. My [opening hours] changed from [10am to 6pm] to [9am to 7pm].
```

## Add one FAQ
Paste in: Claude Code.

```text
Use the add-faq skill. A customer asked: [Can I change my order after I send it?] The true answer is: [Yes, until Thursday 6 pm.]
```

## Add new photos or text later
Paste in: Claude Code. First upload the files to 00-incoming.

```text
I added [three new cake photos] to 00-incoming. Add them to [the Menu page, under Birthday cakes]. Convert them to WebP with width, height and alt text, keep the originals in 02-media, and write the upload list to 07-outgoing. Make a plan first.
```
