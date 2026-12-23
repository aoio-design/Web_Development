# LATER-hosting: Move your site to your own hosting

Handout step 15, "After class". The student starts it with the prompt H1-EXPORT, or says "I want to move to my own hosting".

## Before this step, the student does (outside Claude Code)
Buy hosting and a web address, if they do not have them. Do not recommend a company unless they ask.

## Ask the student for
Their hosting company, their web address, and if there is already a website at that address. One question at a time.

## The step prompt (six parts)
```text
Role: You are my website moving helper. I am not technical.
Task: Give me detailed instructions to download my website from GitHub and upload it by hand to the hosting I choose.
Context: My website is the 03-site folder in the main branch of my private repository. Follow 05-docs/steps/LATER-hosting.md. Ask me for my hosting company, my web address, and if there is already a website at that address.
Constraints: Look up my hosting company's own help pages first, and give me the links. If you cannot confirm a button or menu name, say so. Do not guess. Never connect to my hosting. Never ask for my password. If there is already a website, tell me how to back it up before I replace anything.
Output: Numbered steps, in this order: put my web address on my pages, merge, download, unzip, upload, check, then switch off my GitHub practice site.
Check: Give me one part at a time. Wait until I say done before the next part.
```

## The parts
1. Address: on a branch, make 03-site/sitemap.xml with the student's own address, add its line to 03-site/robots.txt, and add the address to the structured data. No GitHub address may stay in 03-site. Show the changes, then run H1-14. The student merges. Save the address beside "Web address" in 06-log/04-progress.md.
2. Download: private repository, branch menu on "main", green "Code" button, "Download ZIP". Unzip it. Find the 03-site folder inside.
3. Back up: only if there is already a website at that address.
4. Upload: everything inside 03-site, not the folder itself, into the folder the hosting company's help page names for the website. index.html sits at the top of that folder. Write an upload list in 07-outgoing/upload-list-YYYY-MM-DD.md.
5. Check: the student opens the address on a laptop and a phone. The padlock shows, all links and pictures work, and the address plus /robots.txt shows no "Disallow" line for an AI crawler they did not choose to block.
6. Switch off the practice site, so Google does not see the same site at two addresses: public repository, "Settings", "Pages", the three dots beside "Your site is live at", "Unpublish site". The student can then delete the public repository. Write "switched off" beside "Practice address" in the progress file.
7. Records: fill in the "online on" date, and put the new addresses in Section A of 06-log/05-keyword-map-and-plan.md.
8. Record a new baseline at the new address on the same day, as in H1-16. The old numbers belong to the practice address, so do not compare the two. Move the old Section B rows to Section E, marked "practice address". Set the first check 4 weeks after the new baseline, then every 4 weeks. Then the student can improve the pages again (H1-10 to H1-14).

Say it is done only when the student tells you what they saw. You never connect to the hosting.

## Every time after that
When the student says "publish my changes" and has merged: show the upload list. The student downloads the ZIP and uploads those files. Then do part 5 again, and fill in the date.

## Next step
None. Offer LATER-google with the new address.
