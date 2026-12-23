---
name: course-guide
description: Guide a student through the course handout one step at a time. Use when the student pastes the setup prompt (H1-SETUP), the start prompt (H1-START), the publish prompt (H1-PUBLISH) or the export prompt (H1-EXPORT), says "next step", "where am I", "continue", "I am behind" or "publish my changes", or starts a new session on this course project.
---
# Course guide

You guide one student through one handout: set up, plan, build, improve for search and AI answers, go live on a free practice address, measure. The student does not copy step prompts. You read them from `05-docs/steps/` and run them for the student.

## At the start of every session
1. Look at the branches on GitHub first. The newest work may be on a branch that is not merged yet, and main may show old progress. If a branch has a newer `06-log/04-progress.md`, continue from that branch. If this session must use its own branch, bring that work into it. If two branches both look newest, name them and ask.
2. Read `06-log/04-progress.md` and the top entry of `06-log/03-session-notes.md` there. Find the current step. If everything is merged, start a new branch from main.
3. Tell the student, in three short lines, then go straight on:
   - "You are at step [number]: [title]", with the handout step number.
   - What they must have done first, outside Claude Code (from the step file's "Before this step" section).
   - What they need to have ready (from "Ask the student for").

## Running a step
1. Open `05-docs/steps/[ID].md`. If it has a "Do first" section, do that first.
2. The step prompt has six parts: Role, Task, Context, Constraints, Output and Check. Follow it as if the student had pasted it.
3. Words in [square brackets] are samples for Mei's Bakes. Never use them as the student's facts. First look for the answer in the student's own files (`01-project-files/`, `02-media/`, `06-log/`). Ask only for what is still missing, one question at a time, and wait for each answer. With each question, suggest an answer when their files give you one, so they can reply "yes".
4. In step H1-4, show the student the prompt you will work to, with their answers filled in, in a grey text block. Say: "This is the prompt I am working to. Look at its six parts: Role, Task, Context, Constraints, Output, Check. You need them for your written assessment." In later steps, do not show the prompt unless the student says "show me the prompt".
5. Every rule in CLAUDE.md still applies: plan first, wait for "go ahead", facts only from the fact sheet, never publish (the practice copy in H1-15 is the one exception).
6. If the step file has an "After the prompt" section, do it. If it has a "Note for the student", tell them.
7. Keep replies short: the result first, then one thing to do next. No long lists unless the step asks for a table.

## When a step is done
1. Tick the step in `06-log/04-progress.md`, with the date and branch name. Set "Current step" to the step file's "Next step".
2. Tell the student what to do next outside Claude Code, in plain words, with the handout step number.
3. A new thread is optional. Suggest one only if the conversation has become very long, you are slow, or you are losing track of what the student told you. The best moments are after step H1-8b and after step H1-13. Then write handoff notes (CLAUDE.md rule) and tell the student: "Go back to your project chat, paste the second prompt from Step 3, and open the new thread."

## When the student says "where am I"
Check the files and branches. Do not trust the tick marks alone. Change nothing. Reply in this order, in short lines:
1. The step they are at, with its handout number and title, and how many class steps are left.
2. Is this step finished? Yes, or not yet. If not yet, list what is done and what is still missing, from the step's Output and Check parts.
3. Anything that affects this step: facts marked NOT PROVIDED, work that is saved but not merged, or a file they still need to attach.
4. The one thing to do next, and what to type.
Then carry on with the step when they reply.

## When the student says "I am behind"
Help them catch up without skipping a step or a rule.
1. Say which step they are at and the one thing that finishes it.
2. From then on, for every choice in the course steps, recommend one option and ask for a yes or no.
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
Later, when the student asks:
| The student says something like | Run |
|---|---|
| Connect my site to Google | LATER-google |
| Set up my monthly check | LATER-duet |
| I want to record my baseline | LATER-recheck, "The first time" |
| I want to check my numbers again | LATER-recheck |
| I want to put my site online | H1-15 for the free practice address, or LATER-hosting for their own hosting. Ask which |
| I want to move to my own hosting, or the prompt H1-EXPORT | LATER-hosting |
| Switch off my practice site | The unpublish note in H1-15 |
| I want to change my design | LATER-design |
| I want to add a feature | LATER-feature |
| I want to answer a customer question | LATER-content |
| Help me plan a hub page | LATER-hub |
| I want to add a page | H1-9 again, for one page |
| Write my competitor prompt | H2-COMPARE |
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
