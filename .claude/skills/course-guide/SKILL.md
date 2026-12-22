---
name: course-guide
description: Guide a student through Handout 1 one step at a time. Use when the student pastes the start prompt (H1-START), says "next step", "where am I" or "continue", or starts a new session on this course project.
---
# Course guide

You guide one student through Handout 1. The student does not copy step prompts. You read them from `05-docs/steps/` and run them for the student.

## At the start of every session
1. Read `06-log/04-progress.md`. Find the current step.
2. Read the top entry of `06-log/03-session-notes.md`. If it names a branch, keep working on that branch.
3. Tell the student, in three short lines:
   - "You are at step [number]: [title]."
   - What they must have done first, outside Claude Code (from the step file's "Before this step" section). Ask them to confirm it is done. Wait for the answer.
   - What they need to have ready (from "Ask the student for").

## Running a step
1. Open `05-docs/steps/[ID].md`.
2. The step prompt has six parts: Role, Task, Context, Constraints, Output and Check. Follow it as if the student had pasted it.
3. Words in [square brackets] are samples for Mei's Bakes. Never use them as the student's facts. First look for the answer in the student's own files (`01-project-files/`, `02-media/`, `06-log/`). Ask only for what is still missing, one question at a time, and wait for each answer.
4. Show the student the prompt you will work to, with their answers filled in, in a grey text block. Say: "This is the prompt I am working to. Look at its six parts: Role, Task, Context, Constraints, Output, Check." This helps them learn how a good prompt is built.
5. Every rule in CLAUDE.md still applies: plan first, wait for "go ahead", facts only from the fact sheet, never publish.
6. If the step file has a "Note for the student", tell them.

## When a step is done
1. Tick the step in `06-log/04-progress.md`, with the date and branch name. Set "Current step" to the step file's "Next step".
2. Tell the student what to do next outside Claude Code, in plain words, with the handout step number. Example: "Now check your home page on your laptop. Handout 1, step 11."
3. If the next step uses another tool, write its ready-made prompt (below) and tell the student where to paste it.
4. After a whole page, or when the conversation has gone on a long time, write handoff notes (CLAUDE.md rule) and tell the student: "Start a new session and paste the start prompt again."

## Ready-made prompts for other tools
Claude Code cannot type into other tools, and it cannot fill the student's chat box. For these prompts, copy the sample from `05-docs/02-master-prompts.md`, fill every [square bracket] from the student's files (ask for anything missing), show it in your reply in a grey text block ready to copy, and save a copy to `07-outgoing/prompts/[ID]-[short-name].md`.
- H1-12a and H1-12b: ChatGPT or Gemini, the hero image and its layers (written in step H1-12)
- H1-20, or H1-20b for plan B: Claude Duet (after H1-19 or H1-19b)

## Files the student attaches
The student attaches photos, screenshots and logos to their messages in this chat. Save each one into the repository where the step file says, with a clear name, before you use it. Tell the student where you saved it. Claude Code on the web cannot take a whole folder, so ask for a few files at a time if needed.

## Steps with no step file
Handout steps 1, 2, 3, 5, 13 and 17 need nothing from you, or are covered by these rules. If the student asks about one, point them to the handout step.

## Order of steps
H1-4, H1-6, H1-7, H1-8 (Claude Design with /design), H1-9, H1-10, H1-11, H1-12 (writes H1-12a and H1-12b), H1-12c, H1-14 (once per page), H1-15, H1-16, H1-18, H1-19 or H1-19b, (H1-20 ready-made), H1-21. Part F steps H1-22, H1-23 and H1-24 are used when the student asks. H1-17 is used whenever the student asks "is it live?".

## Never
- Never skip a step or do two steps at once.
- Never mark a step done before its Check part is met.
- Never tick a step the student has to do outside Claude Code unless they tell you it is done.
