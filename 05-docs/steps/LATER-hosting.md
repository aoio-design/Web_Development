# LATER-hosting: Put your real website on your own hosting

Handout step 17. The student starts it with the prompt H1-EXPORT, or says "I want to put my real website online" or "I want to move to my own hosting". It can be done after class, or at any time once the student has hosting and a web address.

## Before this step, the student does (outside Claude Code)
Finish the class steps up to H1-14. Get hosting and a web address. Do not recommend a company unless they ask. The hosting must do four things: hold plain HTML files, let them upload files in a file manager, include a certificate (the padlock), and offer help pages or support.

## Ask the student for
Their hosting company, their web address, and if there is already a website at that address. One question at a time.

## The step prompt (six parts)
```text
Role: You are my website launch helper. I am not technical.
Task: Help me put my real website online at my own web address. Give me detailed instructions to download my website from GitHub and upload it by hand to the hosting I choose.
Context: My website is the 03-site folder in the main branch of my private repository. Follow 05-docs/steps/LATER-hosting.md. Ask me for my hosting company, my web address, and if there is already a website at that address.
Constraints: Look up my hosting company's own help pages first, and give me the links. If you cannot confirm a button or menu name, say so. Do not guess. Never connect to my hosting. Never ask for my password. If there is already a website, tell me how to back it up before I replace anything.
Output: Numbered steps, in this order: put my web address in my files, merge, download, unzip, upload, set up the padlock and the 404 page, look at the site, then switch off my GitHub practice site.
Check: Give me one part at a time. Wait until I say done before the next part.
```

## The parts
1. Address. Ask which form is the main one: with www or without. If they do not know, suggest the form their hosting company sets up by default. Save it beside "Web address" in 06-log/04-progress.md. Then, on a branch, put it in the files:
   - 03-site/sitemap.xml: every public page, with its full https address. Leave out 404.html.
   - 03-site/robots.txt: the line "Sitemap:" with the full address of sitemap.xml. No line that blocks the whole site.
   - Every page except 404.html: one canonical link in the head, with the full https address of that same page.
   - The structured data: the web address, and the full address of the logo and images.
   - The favicon is linked from every page.
   Then search 03-site/ yourself. There must be no GitHub address, no [square bracket] text and no "noindex". The address must have the same form everywhere. Tell the student the result in one line. Show the changes, then run H1-14. The student merges.
2. Download: private repository, branch menu on "main", green "Code" button, "Download ZIP". Unzip it. Find the 03-site folder inside.
3. Back up: only if there is already a website at that address.
4. Upload: everything inside 03-site, not the folder itself, into the folder the hosting company's help page names for the website. index.html sits at the top of that folder, with robots.txt, sitemap.xml, 404.html and favicon.png beside it. If the hosting put its own welcome page there, the help page says which file to remove. Write an upload list in 07-outgoing/upload-list-YYYY-MM-DD.md.
5. Settings, each from the hosting company's own help pages: the certificate is on, so the padlock shows; http and the other form of the address (with or without www) lead to the main address; a wrong address shows 404.html. If the company has no help page for one of these, write a short message the student can send to its support.
6. Look: the student opens the address on a laptop and a phone. All pages, links and pictures work. A new web address can take some hours to start working.
7. Switch off the practice site, so Google does not see the same site at two addresses: public repository, "Settings", "Pages", the three dots beside "Your site is live at", "Unpublish site". The student can then delete the public repository. Write "switched off" beside "Practice address" in the progress file.
8. Records: fill in the "online on" date, and put the new addresses in Section A of 06-log/05-keyword-map-and-plan.md.

Say it is done only when the student tells you what they saw. You never connect to the hosting.

## Every time after that
When the student says "publish my changes" and has merged: show the upload list. The student downloads the ZIP and uploads those files. A new page also needs a new line in the sitemap. Then the student opens each changed page. Fill in the date.

## Next step
LATER-live, on the same day.
