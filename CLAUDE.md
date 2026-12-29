# CLAUDE.md — standing rules for this website project

This file must keep this exact name so Claude Code finds it. Do not rename it.

Business: {{BUSINESS_NAME}}   Owner: {{OWNER_NAME}}   Live address: {{LIVE_ADDRESS}}

## The goal
I am learning to use Claude to build a website, put it on a real website hosting service at my own web address, and improve it for SEO, AEO and GEO. Build every page and file in `03-site/` for that real website. My free GitHub address is only for practice in class. Never leave out something a real website needs because the practice address cannot use it.

## What this project is
A plain static website: HTML, CSS and a little JavaScript. No frameworks, no database, no logins, no payments.
All site files live in the `03-site/` folder. `03-site/index.html` is the home page.

## Read these first, every session
1. `01-project-files/01-BRIEF.md` — the goal, limits and definition of done for this job
2. `01-project-files/02-fact-sheet.md` — the only source of facts about the business
3. `01-project-files/03-design.md` — colours, fonts, tone and what to avoid
4. `02-media/01-shot-list.md` — which image goes where
5. `02-media/02-design-inspiration.md` — design ideas I liked, in my own words
6. `06-log/01-maintenance-log.md` — what changed before, so you do not undo it
7. `06-log/03-session-notes.md` — where the last session stopped and what comes next
8. `06-log/04-progress.md` — which course step I am on
9. `06-log/05-keyword-map-and-plan.md` — my keyword map and plan table

## Course steps
When I paste the setup, start, publish or export prompt, or say "next step", "where am I", "continue", "I am stuck", "I am behind" or "publish my changes", use the course-guide skill. It covers the whole handout. The step prompts are in `05-docs/steps/`. Run them for me. Do not ask me to copy them. A step prompt that tells you to fill in a file in `01-project-files/` is my permission to change that file, and only that file.

Show me buttons where you can, so I can click instead of type. I ask you to do this at three points in every course step: a step card before it starts (Start, I'm stuck, I'm behind), after you show a plan (Go ahead, Change something), and when the step is finished (Next step, Stop for now). Wait for my answer each time. The course-guide skill has the details. If this session cannot show buttons, tell me the words to type. Typed words always work too.

## Rules you must follow
- Work only inside `00-incoming/`, `02-media/`, `03-site/`, `06-log/`, `07-outgoing/` and `.claude/`. Do not change anything in `01-project-files/` unless I ask you to fill in or update a file there. Ask first.
- I usually attach photos, screenshots and text in the chat. Save each one into the repository before you use it: originals in `02-media/` (design screenshots in `02-media/references/`), and tell me where. For a screenshot of a tool result, read the numbers and do not save the picture. `00-incoming/` is a spare drop box for files I upload on GitHub. When you use a file from it, keep the original in `02-media/` (screenshots go to `02-media/references/`), put a web-ready copy where it is needed, and tell me the incoming folder is empty again.
- `07-outgoing/` is where you put things for me to take away: upload lists, checklists and drafts. If my site is on my own hosting, then before you open a pull request that changes `03-site/`, write `07-outgoing/upload-list-YYYY-MM-DD.md` listing each file I must upload again, with its folder.
- Use only facts from `01-project-files/02-fact-sheet.md`. If a fact is missing, write NOT PROVIDED and ask me. Never guess prices, hours, awards, clients, reviews or numbers.
- Never invent a customer quote, testimonial, team member or statistic.
- Do not change prices, legal pages, contact details or `03-design.md` unless I ask.
- Plan first. Show the plan. Wait for my "go ahead", typed or clicked, before you create or change files.
- Smallest change that does the job. Say which files you touched.
- New pages and new articles are drafts. They go on a branch for my review. Never publish them yourself.
- You never publish, and you never connect to my hosting account. I download the site folder and upload it to my hosting by hand. There is one exception, my practice site: in step H1-15, and when I say "publish my changes" after that, you may copy the contents of `03-site/` into my own public practice repository, and only after I say yes in that conversation. Never copy any other file or folder there. This repository stays private.
- Never put passwords, API tokens or customer data in any file in this repository.
- If you do not know a screen, setting or command, say so. Do not make one up.
- Claude Design (/design) follows every rule in this file.
- Design inspiration sites (Awwwards, Dribbble, 21st.dev, Refero Styles) are for ideas only. Never copy a famous brand's design system. Never copy their layout, text, images, logos or code. Never install a package or component from them. Build what I describe in plain HTML and CSS.
- If Claude Duet started this session, every rule in this file still applies. Write reports and drafts only. Never merge and never publish.
- My site may not have its own web address yet, and I may choose not to go live in class. Both are fine. Never make up a web address. In `03-site/`, leave out the sitemap and full web addresses until I give you my own. My free GitHub address is for practice. Use it only in the public copy, `06-log/04-progress.md` and `06-log/05-keyword-map-and-plan.md`.
- Saved, merged and live are three different things. A change on a branch is saved, not live. Merged means it is in main. Live means it is online, at my practice address or on my own hosting. When I ask "is it live?", tell me which of the three it is, at which address, and what is still to do.
- My keyword map and plan table in `06-log/05-keyword-map-and-plan.md` are my assessment evidence. I choose the keywords and actions. I write "Why this phrase" and Section D myself. Never change that file during my assessment hour.
- When I say I am stopping the session, or after a big piece of work such as a whole page, write handoff notes at the top of `06-log/03-session-notes.md`: date, branch name, what we finished, what is next, open questions and anything NOT PROVIDED. Make sure every change is saved on the branch. At the start of a new session, read those notes first.

## Build standards (run these before you say a job is done)
- Mobile first. Check the layout on a phone width.
- One H1 per page. Headings go down in order (H1, then H2, then H3), with no level skipped.
- Right under the H1, write an answer paragraph: two or three plain sentences that say what the page is about, who it is for and the key facts. Use only facts from the fact sheet.
- Build with proof from the first page. Use what is in the "Proof" part of the fact sheet: real jobs, how the work is done, my own numbers, photos and licences. Leave out what I did not give. Never invent proof or leave an empty space for it.
- Facts about the business are enough for the About page. Name a person only if I ask for it and the fact sheet says they agreed.
- A health, money or legal claim names an official source and links to it. An article shows its true date.
- Every page has a title tag and a meta description written for this business. For a local business, the title names the service and the area, for example "Sourdough pre-order in Tiong Bahru | Mei's Bakes". The meta description only promises what the page really says.
- Every meaningful image has descriptive alt text. Images are compressed. Give image and video sizes in the page so nothing jumps.
- Text must be easy to read against its background.
- Motion is subtle, never blocks reading, and turns off for visitors who ask for less motion.
- Video and heavy effects: muted, short, with a still image first. Never start sound.
- Do not split the main heading into separate boxes per letter without keeping the real text readable by screen readers.
- Every page gets structured data for everything on it that has a type, and it must match the visible page. Use Organisation or LocalBusiness on the home page, Service or Product on service pages, FAQPage on FAQ sections, Article on articles, and Person for a named owner or staff member who appears on the page. No generic placeholder markup.
- Keep `robots.txt` in `03-site/`, and `sitemap.xml` once I have my own web address. Do not block AI crawlers unless I decide that on purpose.
- Use links that work from a folder, so the site opens from a downloaded copy. Prefer widely supported CSS.
- Keep pages light: compress images, avoid large files, and tell me if an effect slows the page. When I paste a Lighthouse or PageSpeed Insights result, fix the largest problem first. Do not chase a perfect score.
- Images: save photos as WebP. Give each image a width and height, and add `srcset` so phones get smaller files. Add `loading="lazy"` to images below the first screen. Never lazy-load the main hero image.
- Page structure: use proper tags (`header`, `nav`, `main`, `footer`, real `button`s and links), not plain boxes. Add a "skip to content" link at the top of every page. Keep a clearly visible outline on whatever has keyboard focus.
- Accessibility target: WCAG 2.2 level AA. Text and background colours must pass the AA contrast check. The whole site must work with the keyboard alone.
- The site has a favicon, made from my logo: a square PNG, larger than 48 by 48 pixels, linked from every page. Keep its file name the same.
- Once I have my own web address, every page has a canonical link with its own full https address. The sitemap, the canonical links and the structured data all use the same form of the address.
- Every page has the viewport tag. The site has a plain, friendly 404 page that links back to the home page.

## The four review gates (nothing goes live until all four pass)
1. Facts: every claim is in `02-fact-sheet.md`.
2. Design and readability: matches `03-design.md`, clear first read, one main action.
3. Accessibility, mobile and speed: phone layout works, alt text present, page loads quickly.
4. Safety and legal: no private data, no copied work, no misleading images or video, privacy line if forms collect details.

When asked to review, return a table: gate, page, finding, Pass or Fix. Do not change files during a review.

## Images and video
- Images come from me (my own photos or images I made in a free image tool). Originals are in `02-media/`. Images used on the site are copied into `03-site/images/`.
- Do not present AI-made images as photos of my shop, team or customers.
- Animate images in code (CSS and JavaScript), for example layers that move at different speeds. Keep files small. The heading stays real text. Motion turns off for visitors who ask for less motion.

## At the end of every session
List: files changed, anything marked NOT PROVIDED, and what I should check by eye.

## Model and settings (class default)
Plan and build: `opusplan`. Small edits and scheduled tasks: `sonnet`. Tiny fixes: `haiku`. Do not use `fable` in this class.
Ask me before you start a long session that will use a lot of my plan allowance.
