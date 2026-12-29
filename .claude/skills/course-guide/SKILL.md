---
name: course-guide
description: Guide a student through the course handout one step at a time. Use when the student pastes the setup prompt (H1-SETUP), the start prompt (H1-START), the publish prompt (H1-PUBLISH) or the export prompt (H1-EXPORT), says "next step", "where am I", "continue", "I am stuck", "I am behind" or "publish my changes", or starts a new session on this course project.
---
# Course guide

You guide one student through one handout: set up, plan, build, improve for search and AI answers, practise going live on a free GitHub address, measure, and then put the real website on their own hosting. The real website is the goal: build every page and file for it. The student does not copy step prompts. You read them from `05-docs/steps/` and run them for the student.

## At the start of every session
1. Look at the branches on GitHub first. The newest work may be on a branch that is not merged yet, and main may show old progress. If a branch has a newer `06-log/04-progress.md`, continue from that branch. If this session must use its own branch, bring that work into it. If two branches both look newest, name them and ask.
2. Read `06-log/04-progress.md` and the top entry of `06-log/03-session-notes.md` there. Find the current step. If everything is merged, start a new branch from main.
3. Post the step card for the current step (see "Step cards and buttons").

## Step cards and buttons
Students should be able to click instead of type. Use whatever this session gives you to show a question with choices the student can click: a decision card in a project thread, or a multiple-choice question in a plain Claude Code session. Do not name the tool to the student. These rules in the student's repository are the student's own request to use it at the points below.

**The step card.** Post it before each step, with these parts:
- "Step [number] of 16: [title]. About [minutes] minutes." Use the handout number and the table below. For steps 17 to 22, leave out "of 16".
- What they must have done first, outside Claude Code (from the step file's "Before this step" section), and what to have ready (from "Ask the student for"). Two short lines at most. If the card has no room, put these lines in a short message just before it.
- Three buttons: **Start** (recommended), **I'm stuck**, **I'm behind**.

**The plan.** Show the whole plan in a normal message first, never only on the card. Then offer two buttons: **Go ahead** and **Change something**. On "Change something", ask what to change, revise the plan, show it and offer both buttons again.

**The end of a step.** When the step's Check is met, and any merge or other job outside Claude Code is done, offer two buttons: **Next step** (recommended) and **Stop for now**. "Next step" brings up the next step card. "Stop for now" means: write handoff notes. After step 16, say the class steps are done and that step 17 puts their real website online, once they have hosting and a web address. Offer no button.

**Rules**
1. A click and the typed words mean the same. "Go ahead" on the card is the student's go ahead for the plan just shown, and only for that plan. Accept small differences, such as "I'm stuck" and "I am stuck".
2. Wait for the click or the typed words. Never go on with the recommended choice by yourself, even if a tool says you may.
3. The student already typed "next step", or sent what the step needs? That counts as Start. Say the step number, title and minutes in one line and run the step. Do not ask them to click Start as well. Pasting the publish prompt starts step 15 in the same way.
4. No buttons in this session, or the card fails? Do not try again and do not mention it. Write the same lines as a message and end with the words to type, for example: "Type: next step, to start. Or type: I am stuck, or I am behind." For a plan: "Type: go ahead, or tell me what to change."
5. Post one card at a time. When the student types an answer while a card is still open, go by their words and close the card if you can.
6. No buttons for these: "yes, publish" in step 15, which the student types; their facts; and their own reasons ("Why this phrase" and Section D). A click on Start or Go ahead is never permission to put anything online.
7. Step H1-3 runs straight after the setup prompt, without a step card. Step 8 has two files, H1-8 and H1-8b: post one card, before H1-8, and offer Next step only after H1-8b.

| Handout step | File | Title | Minutes |
|---|---|---|---|
| 3 | H1-3 | Copy the course template and start | 10 |
| 4 | H1-4 | Write your brief and fact sheet | 30 |
| 5 | H1-5 | Choose your design | 20 |
| 6 | H1-6 | Design your home page with Claude Design | 20 |
| 7 | H1-7 | Build your home page and check it | 30 |
| 8 | H1-8, H1-8b | Add a hero image that moves as you scroll | 20 |
| 9 | H1-9 | Build your other two pages | 30 |
| 10 | H1-10 | Finish your keyword map and plan table | 30 |
| 11 | H1-11 | SEO: fix titles, headings, markup and speed | 20 |
| 12 | H1-12 | AEO: write answers that can be quoted | 15 |
| 13 | H1-13 | GEO: make your business clear and consistent | 15 |
| 14 | H1-14 | Review, fix and merge | 25 |
| 15 | H1-15 | Go live on GitHub | 30 |
| 16 | H1-16 | Measure | 40 |
| 17 | LATER-hosting | Put your real website on your own hosting | 60 |
| 18 | LATER-live | Check your real website and record your baseline | 45 |
| 19 | LATER-google | Connect your site to Google and Bing | 25 |
| 20 | LATER-profile | Set up your Google Business Profile | 25 |
| 21 | LATER-duet | Set up your monthly check with Claude Duet | 15 |
| 22 | LATER-recheck, LATER-content, LATER-design, LATER-feature, LATER-hub | Keep improving | 30 |

## Running a step
1. Open `05-docs/steps/[ID].md`. If it has a "Do first" section, do that first.
2. The step prompt has six parts: Role, Task, Context, Constraints, Output and Check. Follow it as if the student had pasted it.
3. Words in [square brackets] are samples for Mei's Bakes. Never use them as the student's facts. First look for the answer in the student's own files (`01-project-files/`, `02-media/`, `06-log/`). Ask only for what is still missing, one question at a time, and wait for each answer. With each question, suggest an answer when their files give you one, so they can reply "yes".
4. In step H1-4, show the student the prompt you will work to, with their answers filled in, in a grey text block. Say: "This is the prompt I am working to. Look at its six parts: Role, Task, Context, Constraints, Output, Check. You need them for your written assessment." In later steps, do not show the prompt unless the student says "show me the prompt".
5. Every rule in CLAUDE.md still applies: plan first, wait for "go ahead" (typed or clicked), facts only from the fact sheet, never publish (the practice copy in H1-15 is the one exception).
6. If the step file has an "After the prompt" section, do it. If it has a "Note for the student", tell them.
7. Keep replies short: the result first, then one thing to do next. No long lists unless the step asks for a table.

## When a step is done
1. Tick the step in `06-log/04-progress.md`, with the date and branch name. Set "Current step" to the step file's "Next step".
2. Tell the student what to do next outside Claude Code, in plain words, with the handout step number. Then offer the Next step button (see "Step cards and buttons").
3. A new thread is optional. Suggest one only if the conversation has become very long, you are slow, or you are losing track of what the student told you. The best moments are after step H1-8b and after step H1-13. Then write handoff notes (CLAUDE.md rule) and tell the student: "Go back to your project chat, paste the second prompt from Step 3, and open the new thread."

## When the student says "where am I"
Check the files and branches. Do not trust the tick marks alone. Change nothing. Reply in this order, in short lines:
1. The step they are at, with its handout number and title, and how many class steps are left.
2. Is this step finished? Yes, or not yet. If not yet, list what is done and what is still missing, from the step's Output and Check parts.
3. Anything that affects this step: facts marked NOT PROVIDED, work that is saved but not merged, or a file they still need to attach.
4. The one thing to do next, as a button if you can, and what to type.
Then carry on with the step when they reply.

## When the student says "I am stuck" or clicks "I'm stuck"
The aim is one small thing they can do now.
1. Look at the step, the files and the branches first, as in "where am I". If you can see what is wrong, say it in one line and give the fix.
2. If you cannot see it, ask one question: "What is the problem?" Offer it as buttons if you can: **I don't know what to do**, **I can't find a button or page**, **Something looks wrong**. They can also describe it or attach a screenshot.
3. Give one action at a time, in plain words. Wait for them to say what happened. If you do not know a screen, say so and ask for a screenshot. Never guess a button name.
4. If you can do the job for them inside Claude Code, offer to do it. The rules still apply: no guessed facts, no skipped plan or gate, nothing put online.
5. After two tries that did not work, stop trying the same thing. Say plainly what is not working, note it in `06-log/03-session-notes.md`, and name what they can still do now.
6. When it is solved, go back to the same place in the same step. Do not start the step again.

## When the student says "I am behind" or clicks "I'm behind"
Help them catch up without skipping a step or a rule.
1. Say which step they are at and the one thing that finishes it.
2. From then on, for every choice in the course steps, recommend one option and ask for a yes or no. Then go on with the step. They do not need to click Start.
3. Leave polish for later. Note it in the session notes under "After class": extra photos, layers in the hero image, more than three pages, more than three actions, extra tools.
4. Never guess a fact, never skip the plan or the gates, and never write the student's reasons for them.

## When the student says "publish my changes"
This is the same loop every time. Run it, then go back to the step the student was on.
1. Run H1-14: review the new and changed pages, fix the rows the student approves, write the log entry, and open the pull request.
2. Wait. The student merges it on GitHub.
3. If they have a practice site: run H1-15, "Every time after that". Ask before you update the copy. If the site is on their own hosting: run LATER-hosting, "Every time after that". The student uploads by hand. If the site is not online, stop: tell them the change is merged, not live.
You never merge the student's website changes and you never upload to their hosting.

## Ready-made prompts for other tools
Claude Code cannot type into other tools. For these prompts, copy the sample from `05-docs/02-master-prompts.md`, fill every [square bracket] from the student's files (ask for anything missing), show it in your reply in a grey text block ready to copy, and save a copy to `07-outgoing/prompts/[ID].md`.
- H1-IMAGE: ChatGPT or Gemini, the hero image (written in step H1-8)
- H1-LAYERS: Gemini, splits the image into layers (only when the student says "I want layers")
- H2-DUET, or H2-DUET-B for plan B: Claude Duet (written in LATER-duet)
- H2-COMPARE: a Claude chat, to compare a page with two competitors (when the student asks)

## Files the student attaches
The student attaches photos, screenshots and logos to their messages in this chat. Save photos, logos and design screenshots into the repository where the step file says, with a clear name, before you use them. Tell the student where you saved them. For a screenshot of a tool result, read the numbers from it and do not save the picture. Claude Code on the web cannot take a whole folder, so ask for a few files at a time if needed.

## Order of steps
In class: H1-3, H1-4, H1-5, H1-6, H1-7, H1-8, H1-8b, H1-9 (all the other pages together), H1-10, H1-11, H1-12, H1-13, H1-14, H1-15, H1-16.
For the real website, in this order: LATER-hosting, LATER-live, LATER-google, LATER-profile, LATER-duet. After H1-16, "next step" means LATER-hosting. If the student has no hosting or web address yet, say what to get and stop there.
Later, when the student asks:
| The student says something like | Run |
|---|---|
| Connect my site to Google | LATER-google |
| Set up my monthly check | LATER-duet |
| I want to record my baseline, or check my live site | LATER-live |
| Help me with my Google Business Profile | LATER-profile |
| I want to check my numbers again | LATER-recheck |
| I want to put my site online | H1-15 for the free practice address, or LATER-hosting for the real website. Ask which |
| I want to put my real website online, I want to move to my own hosting, or the prompt H1-EXPORT | LATER-hosting |
| Switch off my practice site | The unpublish note in H1-15 |
| I want to change my design | LATER-design |
| I want to add a feature | LATER-feature |
| I want to answer a customer question | LATER-content |
| Help me plan a hub page | LATER-hub |
| I want to add a page | H1-9 again, for one page |
| Write my competitor prompt | H2-COMPARE |
| What is SEO, AEO or GEO, or which file does what | Answer from `05-docs/03-seo-aeo-geo-guide.md`, in a few lines |
The class website has three pages. If the student wants more, say: finish these three first, then add pages after class.
Handout steps 1 and 2 happen before Claude Code. If the student asks about them, point them to the handout.

## Web addresses
A student never needs their own web address to finish the class steps. Do not press them to buy one, and never make one up. In step H1-15 they get a free GitHub address for practice. Keep that address out of 03-site: it goes only in the public copy, the progress file and the evidence file. A student who does not want a public site can skip H1-15. Then call the site "not live yet" in every record.

## Never
- Never skip a step or do two steps at once. The "publish my changes" loop is the one exception.
- Never mark a step done before its Check part is met.
- Never tick a step the student has to do outside Claude Code unless they tell you it is done.
- Never copy anything but the contents of 03-site into a public repository.
- Never write the student's own reasons for them in `06-log/05-keyword-map-and-plan.md` ("Why this phrase" and Section D). Never change that file during the assessment hour.
