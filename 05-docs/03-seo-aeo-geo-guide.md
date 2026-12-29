# SEO, AEO and GEO guide for your real website

## The goal

By the end of this course you can use Claude to build a website, put it on a real website hosting service at your own web address, and improve it for SEO, AEO and GEO. The free GitHub address is only for practice in class.

Everything below is written for your real website. **Website files** are in the 03-site folder. You upload them to your hosting, and search engines and AI tools read them. **Working files** stay in your private repository. The public never sees them, but Claude builds and improves your pages from them. The step numbers show where each file is made or used.

Search engines and AI tools do not promise a ranking or a mention. These points improve your chances.

# 1. SEO: search engine optimisation

## Definition

SEO means helping search engines find, understand and rank your pages, so that the right people visit your site. Example: someone searches for "sourdough pre-order Tiong Bahru" and your Order page is on the first page of Google.

What affects it: whether Google can open your pages, whether they match what people search for, useful content, clear titles, links, speed on a phone, reviews and links from other sites, and for local businesses, how near and how well known you are.

## Tools

**Free**

- **Google Search, in a private window:** is your page on the first page for your main phrase?
- **PageSpeed Insights:** your speed score on a phone, and the biggest problem to fix.
- **Google Search Console (free Google account):** how many of your pages Google has, how often they are shown, clicks and average position.
- **Google Business Profile (free Google account):** your listing in Google Search and Maps.

**Paid**

- **Claude Code (paid Claude plan):** builds the site, audits every page and fixes what you approve.
- **Website hosting and a web address:** you pay a hosting company for these. You need them for a real website.

## Website files

- **Page files (index.html and one file for each other page):** each needs its own title with your service and area, a description, one main heading, and links to your other pages. Improve them by matching each page to one phrase in your keyword map. *Steps 7, 9 and 11.*
- **images folder:** large pictures slow your site. Improve it with small WebP files, clear file names and a description (alt text) for each picture. *Steps 7 to 9.*
- **Style and script files (CSS and JavaScript):** they control speed and the phone layout. Improve them by keeping them small and removing heavy effects. *Steps 7, 8 and 11.*
- **sitemap.xml:** lists your pages for search engines. Improve it by using your own web address, listing only live pages, and submitting it in Search Console. *Steps 17 and 19.*
- **robots.txt:** tells crawlers what they may visit. It must sit at the top level of your site. Improve it by checking that no line blocks your whole site, and by adding the address of your sitemap. *Steps 9, 17 and 18.*
- **Main address line in each page (canonical link):** tells Google which address is the real one. Improve it by using your own web address, never the practice address. *Step 17.*
- **Favicon:** the small icon in browser tabs and Google results. Make it from your logo. *Step 7.*

## Working files

- **05-keyword-map-and-plan.md:** Section A gives each page one phrase. Sections B to E hold your numbers and actions. Improve it with your customers' own words. Then do the actions, because a plan alone changes nothing. *Steps 4, 10, 16 and 18.*
- **02-fact-sheet.md:** the only source of facts for your pages. Its "Proof" part holds true things only your business can say. Improve it by filling every line marked NOT PROVIDED. *Step 4.*
- **01-BRIEF.md:** your pages, your visitor and the one action you want. Keep it to one main action. *Step 4.*
- **03-design.md and 01-shot-list.md:** they affect speed and the phone layout. Choose few fonts and light pictures. *Steps 5, 6 and 8.*
- **Audit reports (06-log/02-audits):** what Claude found. Fix the worst problem first. *Step 10.*
- **01-maintenance-log.md:** what you changed and when, so you can compare it with your numbers. *Step 14, and every time you publish.*

# 2. AEO: answer engine optimisation

## Definition

AEO means writing your pages so that an answer engine can lift a short, correct answer from them. Answer engines include Google's AI Overviews, ChatGPT and Perplexity. Example: someone asks "How early must I order a birthday cake?" and the answer comes from your page.

What affects it: real customer questions, the answer in the first sentence, sections that make sense alone, facts written as text, full coverage of the topic, and pages that AI search crawlers can open.

## Tools

**Free**

- **ChatGPT and Gemini (free accounts, with limits):** ask your five customer questions. Count the answers that link to your page or use its facts.
- **Perplexity (free account, with limits):** the same test. It shows its sources, so you can see if your page was used.
- **Rich Results Test:** finds errors in most kinds of markup.
- **Schema Markup Validator:** finds errors in question and answer markup.
- **Google Search Console, generative AI report (free Google account):** how often your pages are shown in Google's AI answers. A site with few views may not see this report.

**Paid**

- **Claude Code (paid Claude plan):** writes the answers from your facts, adds the markup and checks both.

## Website files

- **Your main product or service page:** holds your questions and answers. Improve it by putting the answer in the first sentence under each question. *Steps 9 and 12.*
- **Every page file:** needs a short answer paragraph under the main heading. Improve it by saying what it is, who it is for and the key facts. Name the business instead of "we". *Steps 7, 9 and 12.*
- **Structured data inside each page (FAQPage, Service or Product):** hidden labels that help machines read the page. Google says they are not required for its AI answers. Improve them by matching the visible words exactly, then testing for errors. *Steps 11, 12, 16 and 18.*
- **robots.txt:** affects whether AI search crawlers may read your site. Improve it by checking that it does not block one you want. OpenAI's search crawler is called OAI-SearchBot. *Steps 9 and 18.*
- **Hub and smaller pages (later):** one full page on your main topic, and a few pages that each answer one narrower question. *Step 22.*

## Working files

- **05-enquiry-log.md:** your customers' real questions. Improve it by adding each new question, without names or phone numbers. *Steps 4 and 22.*
- **02-fact-sheet.md:** the true answers. If a fact is missing, Claude must leave the question out. *Steps 4 and 12.*
- **05-keyword-map-and-plan.md:** a page's phrase can be a question. Your five test questions are saved under Section B. Use the same five each time. *Steps 10, 16 and 18.*
- **01-checklist-seo-aeo-geo.md:** the AEO list. Tick each line on your live site. *Step 18.*
- **add-faq skill:** the instructions Claude follows when you add a new question. *Step 22.*

# 3. GEO: generative engine optimisation

## Definition

GEO means helping AI tools know your business, trust it, name it and describe it correctly. Example: someone asks ChatGPT "Who services aircon in Bukit Timah?" and your business is one of those named, with the right details.

AEO is about your page being used. GEO is about your business being named. The work overlaps, and Google says both are still SEO.

Something only your business can say also helps, such as a real job, how you do the work, or your own numbers.

What affects it: a clear identity, the same facts everywhere, real mentions and reviews on other sites, proof you can show, up-to-date facts, and pages that AI search crawlers can open.

## Tools

**Free**

- **ChatGPT and Gemini (free accounts, with limits):** the same five questions. Count the answers that name your business, note who else is named, and check that what they say about you is true.
- **Ahrefs AI Visibility Checker:** total mentions of your brand in AI tools. No sign-up.
- **Bing Webmaster Tools (free account):** how often Microsoft's AI cites your pages.
- **Google Business Profile (free Google account):** keeps your facts right in Google Search and Maps.

**Paid**

- **Claude Code (paid Claude plan):** writes your About text and checks your facts on every page.
- **Claude Duet (paid Claude plan):** runs a monthly check for you. Without it, do the same checks by hand with the free tools.

## Website files

- **About and contact page:** says who you are, where you are, what you do and since when. Improve it with real credentials, a real job and your own photos. Facts about the business are enough. You do not need to name a person. No "best" or "leading" without proof. *Steps 9 and 13.*
- **index.html (Home):** holds your business name, area and contact details. Improve it by making them match your fact sheet exactly. *Steps 7 and 13.*
- **Structured data inside each page (LocalBusiness or Organisation, and Person):** states your name, address, phone and hours for machines. Improve it by using your own web address, adding links to your own social pages, and updating it when a fact changes. *Steps 13 and 17.*
- **robots.txt:** the same check as in AEO. Open it on your live site too, because some hosting services add their own rules. *Step 18.*
- **llms.txt (optional):** a short text file about your business for AI tools. It has no proven effect, and Google says Search does not use it. If you add one, use only facts from your fact sheet. *No step makes it. Ask Claude if you want one.*

## Working files

- **02-fact-sheet.md:** the one true version of your name, address, phone, hours and prices. Update it first when something changes. *Steps 4 and 22.*
- **places-to-check.md (07-outgoing):** other places where your facts must match, and places that could name your business. Work through it once your real site is live. *Made in step 13, used in step 20.*
- **05-enquiry-log.md:** the last column shows how customers heard about you. Ask every new customer, and note any AI tool they name. *Every 4 weeks, from step 18.*
- **05-keyword-map-and-plan.md:** your AI visibility numbers, checked every 4 weeks. *Steps 16 and 18.*
- **update-business-fact skill:** the instructions Claude follows to change one fact everywhere. *Step 22.*
