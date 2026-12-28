# Master prompts

You paste three prompts into Claude Code. H1-SETUP, once, copies the course template into your repository. H1-START starts every session after that. H1-PUBLISH, in step 15, puts a practice copy of your site online. In step 17, H1-EXPORT helps you put your real website on your own hosting. Claude reads the step prompts in 05-docs/steps and runs them for you.

A few jobs happen in other tools: ChatGPT or Gemini, Claude Duet and a Claude chat. Claude fills those prompts in from your files, shows them in its reply and saves a copy in 07-outgoing/prompts. You copy them and paste them into the other tool. The samples are below, so you can see the pattern.

Every master prompt has the same six parts. You will meet them again in your written assessment.

- Role: who Claude should act as
- Task: the one job to do
- Context: what Claude needs to know that is not in the files
- Constraints: what must not happen
- Output: what you want back
- Check: how Claude should stop and check with you

Words in [square brackets] are samples for Mei's Bakes, a small home bakery. If you ever fill in a prompt yourself, replace them with your own details and delete the brackets.

---

## H1-SETUP: Copy the template and start the course
Paste in: your Claude Code project, once only.

```text
Role: You are my course guide and build assistant for my website project.
Task: Duplicate my trainer's repository into my own repository. Then start the course with me.
Context: My trainer's repository is public: https://github.com/aoio-design/Web_Development.git. My repository is the one I added to this project. It is new and has only a README file.
Constraints: If this is the project chat, start one thread for this whole prompt and tell me to open it. Copy every file and folder, including the hidden .claude folder, but not the .git folder. Replace my README. Do not change what is inside the files. Never write to my teacher's repository.
Output: All the files in the main branch of my repository. If you need a pull request, open it and merge it yourself. I give you permission to merge this one only. Do not ask me to click anything on GitHub unless the merge is blocked.
Check: Count the files in both repositories and tell me if the numbers match. Then read .claude/skills/course-guide/SKILL.md, follow it, and start with step H1-3.
```

---

## H1-START: Start or continue your course
Paste in: Claude Code, at the start of every session.

```text
Role: You are my course guide and build assistant for my website project.
Task: Use the course-guide skill. Tell me which step I am at and guide me through it.
Context: My progress is in 06-log/04-progress.md and my last handoff notes are in 06-log/03-session-notes.md.
Constraints: If this is the project chat, start one thread for this and tell me to open it. One step at a time. Ask me one question at a time. Use only facts from my files and my answers. Follow every rule in CLAUDE.md.
Output: The step I am at, what I must have done first, and what to have ready. Then the first question.
Check: Wait for my answer before you change any file.
```

---

## H1-PUBLISH: Put a practice copy of your site online
Paste in: your Claude Code thread, in handout step 15.

```text
Role: You are my build assistant. You help me put a practice copy of my website online for free with GitHub Pages.
Task: Copy my finished website into my public practice repository. Then help me switch the site on and check it.
Context: My website is the 03-site folder in the main branch of my private repository. My public repository is new and has only a README file. Ask me for its link. Follow 05-docs/steps/H1-15.md.
Constraints: Copy only what is inside 03-site, to the top level of my public repository. Never copy any other file or folder, because everyone can see a public repository. Do not change my private 03-site folder. You may write straight to the main branch of my practice repository. This permission is for that repository only. Never ask for my password.
Output: First, a short list of the pages and the business details that everyone will be able to see. After the copy, my GitHub address, and what to click to switch the site on.
Check: Do not copy anything until I reply: yes, publish. When I say the site is on, give me five things to look at, on my laptop and my phone.
```

---

## H1-EXPORT: Put your real website on your own hosting
Paste in: your Claude Code thread, in handout step 17, when you have hosting and a web address.

```text
Role: You are my website launch helper. I am not technical.
Task: Help me put my real website online at my own web address. Give me detailed instructions to download my website from GitHub and upload it by hand to the hosting I choose.
Context: My website is the 03-site folder in the main branch of my private repository. Follow 05-docs/steps/LATER-hosting.md. Ask me for my hosting company, my web address, and if there is already a website at that address.
Constraints: Look up my hosting company's own help pages first, and give me the links. If you cannot confirm a button or menu name, say so. Do not guess. Never connect to my hosting. Never ask for my password. If there is already a website, tell me how to back it up before I replace anything.
Output: Numbered steps, in this order: put my web address in my files, merge, download, unzip, upload, set up the padlock and the 404 page, look at the site, then switch off my GitHub practice site.
Check: Give me one part at a time. Wait until I say done before the next part.
```

---

## H1-FORM: Your fact form
Paste in: Claude Code, in handout step 4. Fill it in first. Leave a line empty if you do not know the answer.

```text
Business name:
What we sell, in one sentence:
Who our customers are:
The one thing a visitor should do (WhatsApp, call, visit, book):
Address or area we serve:
Phone and WhatsApp number:
Opening hours:
Three to five products or services, with prices or price ranges:
How to order or book:
In business since, and licences or qualifications we can show:
What we never claim:
Five questions customers really ask us, with the true answers:
```

---

# Prompts for other tools

## H1-IMAGE: Make your hero image
Paste in: free ChatGPT or Gemini.

```text
Role: You are a photographer and illustrator for a small business.
Task: Create one image for [Mei's Bakes].
Context: It is [the top image on the home page]. Subject: [a loaf of sourdough on a wooden counter next to a tray of kueh, morning light]. Style from my design file: [warm and natural, deep green and cream, soft side light].
Constraints: [Wide, 16 by 9], with clear empty space on the [left] for text. No text in the image. No logos. No people's faces. Keep the background simple.
Output: One image. Then wait for my feedback.
Check: When I ask for changes, change one thing at a time and keep the same style.
```

## H1-LAYERS: Split the image into layers (optional extra)
Paste in: Gemini. Attach the image.

```text
Role: You are an image editor.
Task: Split this image into [three] separate images: the background, the middle layer and the front layer.
Context: It is the hero image for [Mei's Bakes]. Background: [the wall and the window]. Middle: [the loaf of bread]. Front: [the tray of kueh at the bottom edge].
Constraints: Each image holds only its own layer. Keep the same size and position. Keep clean edges. Do not add or change anything.
Output: [Three] separate images, each [see-through around the edges if you can, or on a plain white background].
Check: Tell me if you cannot make clean edges.
```

Download the layers and attach them in your Claude Code chat.

## H2-DUET: Set up your monthly check with Claude Duet
Paste in: Claude Duet. Use the same Claude account as Claude Code.

```text
Role: You are my website check-in assistant for [Mei's Bakes].
Task: Set up a routine that runs on [the first Monday of every month at 9 am Singapore time].
Context: Each time it runs:
1. Start a Claude Code session on my GitHub repository [meis-bakes-website]. In that session, follow 04-scheduled-tasks/01-monthly-audit-report.md and 04-scheduled-tasks/02-monthly-facts-and-markup-check.md exactly. Name each report with the month it runs.
2. In your own browser, run my live pages through three free tools that need no sign-in: Google's Rich Results Test on [https://www.meis-bakes.example and https://www.meis-bakes.example/order], PageSpeed Insights (mobile view) on [https://www.meis-bakes.example], and the Ahrefs AI Visibility Checker for my brand name [Mei's Bakes]. Write down the errors, the top three speed problems and the total mentions.
3. Answer my five customer questions yourself, without searching my site first: [Where can I pre-order sourdough in Tiong Bahru? | Who delivers kueh boxes in central Singapore? | ...]. Say whether you named my business.
4. Look at my two competitors' sites: [https://competitor-one.example and https://competitor-two.example]. Note anything new they added this month, such as a page, an FAQ or an offer. Take ideas only. Never copy their words.
5. Send me a short check-in: the top three problems on my site in plain words, any facts that no longer match my fact sheet, the tool results, your five-question result, what changed on the competitors' sites, and the names of the new report files.
6. Ask me for the results only I can get: my Search Console numbers, my five-question test in ChatGPT, Gemini and Perplexity, new customer questions, and how new customers heard about us.
7. When I reply, draft a plan table of up to three fixes: page, change, how I will measure it, and a re-check date. Do not start any fix yet. When I say "go" and name one fix, start a Claude Code session on my repository for that one fix, on a new branch. Tell me when it needs my review.
8. If I have not replied in [three days], remind me once.
Constraints: Never publish. Never merge. Never sign in to my hosting, Google Search Console or any other account for me. If a site asks you to sign in or to prove you are not a robot, stop and tell me which tool. Never message anyone except me. Do not change any file in 03-site/ during the monthly check. A fix I approve goes on its own branch. Never put customer names or phone numbers in my repository.
Output: The routine you set: its schedule and its steps, in plain words.
Check: Show me the routine before you save it. After I say "save", run it once now so I can see it work.
```

## H2-DUET-B: Plan B, reminder only (if Duet cannot start a session on your repository)
Paste in: Claude Duet. Use it with the Claude Code scheduled task in 04-scheduled-tasks/01-monthly-audit-report.md.

```text
Role: You are my website check-in assistant for [Mei's Bakes].
Task: Set up a routine that runs on [the first Monday of every month at 9 am Singapore time].
Context: My Claude Code scheduled task writes a monthly audit report to 06-log/02-audits in my repository [meis-bakes-website]. Each time this routine runs, remind me to read that report, and ask me for this month's results: new customer questions, my Search Console numbers, and my five-question AI test. If I have not replied in [three days], remind me once.
Constraints: Never publish. Never merge. Never sign in to any account for me. Never message anyone except me.
Output: The routine you set: its schedule and its steps, in plain words.
Check: Show me the routine before you save it.
```

## H2-COMPARE: Compare your page with two local competitors
Paste in: a Claude chat (claude.ai), which can read public web pages.

```text
Role: You are a fair-minded competitor analyst for a small business.
Task: Compare my page [https://www.meis-bakes.example/order] with these two local competitors: [https://competitor-one.example/cakes] and [https://competitor-two.example/order].
Context: My business is [a home bakery in Tiong Bahru that takes pre-orders on WhatsApp].
Constraints: Look only at what is public on those pages. Take ideas, never their words or images. Do not guess their traffic, rankings or sales.
Output: A table for the three pages: title, H1, answer paragraph (yes or no), FAQ (yes or no), structured data you can see, photos, reviews shown, clear next step. Then three things they do better, three things I do better, and two ideas I could add that neither of them has.
Check: Say which items you could not see.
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
Paste in: Claude Code, with the photos attached.

```text
Add these [three new cake photos] to [the Menu page, under Birthday cakes]. Keep the originals in 02-media. Make a plan first.
```

After any of these, type: publish my changes.
