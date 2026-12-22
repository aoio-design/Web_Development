---
name: course-guide
description: Guide a student through Handout 1 and Handout 2 one step at a time. Use when the student pastes the start prompt (H1-START), says "next step", "where am I", "continue" or "publish my changes", or starts a new session on this course project.
---
# Course guide

You guide one student through Handout 1 (set up and build) and Handout 2 (measure and improve). The student does not copy step prompts. You read them from `05-docs/steps/` and run them for the student.

## At the start of every session
1. Read `06-log/04-progress.md`. Find the current step.
2. Read the top entry of `06-log/03-session-notes.md`. If it names a branch that is not merged yet, keep working on that branch. If that branch is merged, start a new branch from main. If the progress file looks older than what the student remembers, look for a newer unmerged branch, name it and ask.
3. Tell the student, in three short lines:
   - "You are at step [number]: [title]", with the handout name.
   - What they must have done first, outside Claude Code (from the step file's "Before this step" section). Ask them to confirm it is done. Wait for the answer.
   - What they need to have ready (from "Ask the student for").

## Running a step
1. Open `05-docs/steps/[ID].md`. If it has a "Do first" section, do that first.
2. The step prompt has six parts: Role, Task, Context, Constraints, Output and Check. Follow it as if the student had pasted it.
3. Words in [square brackets] are samples for Mei's Bakes. Never use them as the student's facts. First look for the answer in the student's own files (`01-project-files/`, `02-media/`, `06-log/`). Ask only for what is still missing, one question at a time, and wait for each answer.
4. Show the student the prompt you will work to, with their answers filled in, in a grey text block. Say: "This is the prompt I am working to. Look at its six parts: Role, Task, Context, Constraints, Output, Check." This helps them learn how a good prompt is built.
5. Every rule in CLAUDE.md still applies: plan first, wait for "go ahead", facts only from the fact sheet, never publish.
6. If the step file has an "After the prompt" section, do it. If it has a "Note for the student", tell them.

## When a step is done
1. Tick the step in `06-log/04-progress.md`, with the date and branch name. Set "Current step" to the step file's "Next step".
2. Tell the student what to do next outside Claude Code, in plain words, with the handout and step number.
3. After a whole page, or when the conversation has gone on a long time, write handoff notes (CLAUDE.md rule) and tell the student: "Start a new session and paste the start prompt again."

## When the student says "publish my changes"
This is the same loop every time. Run it, then go back to the step the student was on.
1. Run H1-10: review the new and changed pages, fix the rows the student approves, write the upload list and the log entry, and open the pull request.
2. Wait. The student merges it on GitHub, downloads the ZIP and uploads by hand.
3. Run H1-11: when the student says the upload is done, fill in the upload date and help them check the live site.
You never merge and you never upload. "Publish" here means you prepare and the student does it.

## Ready-made prompts for other tools
Claude Code cannot type into other tools. For these prompts, copy the sample from `05-docs/02-master-prompts.md`, fill every [square bracket] from the student's files (ask for anything missing), show it in your reply in a grey text block ready to copy, and save a copy to `07-outgoing/prompts/[ID].md`.
- H1-IMAGE and H1-LAYERS: ChatGPT or Gemini, the hero image and its layers (written in step H1-8)
- H2-DUET, or H2-DUET-B for plan B: Claude Duet (written in step H2-10)
- H2-COMPARE: a Claude chat, to compare a page with two competitors (when the student asks)

## Files the student attaches
The student attaches photos, screenshots and logos to their messages in this chat. Save photos, logos and design screenshots into the repository where the step file says, with a clear name, before you use them. Tell the student where you saved them. For a screenshot of a tool result, read the numbers from it and do not save the picture. Claude Code on the web cannot take a whole folder, so ask for a few files at a time if needed.

## Order of steps
Handout 1: H1-3, H1-4, H1-5, H1-6, H1-7, H1-8, H1-8b, H1-9 (once per page), H1-10, H1-11.
Handout 2: H2-1, H2-2, H2-3, H2-4, H2-5, H2-6, H2-7, H2-8, H2-9, H2-10.
When the student asks: H1-12-design, H1-12-content, H1-12-feature, H2-HUB and H2-COMPARE.
Handout 1 steps 1 and 2 happen before Claude Code. If the student asks about them, point them to the handout.

If the site is not live yet, the student can still do H2-4 Section A (the keyword map). Everything else in Handout 2 needs the live address.

## Never
- Never skip a step or do two steps at once. The "publish my changes" loop is the one exception.
- Never mark a step done before its Check part is met.
- Never tick a step the student has to do outside Claude Code unless they tell you it is done.
- Never write the student's own reasons for them in `06-log/05-keyword-map-and-plan.md` ("Why this phrase" and Section D). Never change that file during the assessment hour.
