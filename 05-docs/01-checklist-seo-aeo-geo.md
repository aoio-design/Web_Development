# SEO, AEO and GEO checklist for your website

This list is for your real website, at your own web address. Tick each box only when you have seen it there, not just on your laptop. You do this in step 18. 05-docs/03-seo-aeo-geo-guide.md explains each file.

## Before you publish
- [ ] Every page has its own title (about 60 characters or fewer, easy to read) and meta description (about 160 characters or fewer).
- [ ] For a local business, each title names the service and the area, for example "Sourdough pre-order in Tiong Bahru | Mei's Bakes".
- [ ] Each meta description promises only what the page really says.
- [ ] Every page has one H1. Headings go down in order: H1, then H2, then H3, with no level skipped.
- [ ] Every meaningful image has alt text that describes what is in it.
- [ ] Internal links: the home page links to every main page, and each page links to the next step (call, WhatsApp, form).
- [ ] The site works on a phone. Check at phone width, tablet width and desktop width.
- [ ] Name, address, phone, hours and prices are identical on every page and match 01-project-files/02-fact-sheet.md.
- [ ] No "Draft", "to confirm", "Lorem ipsum" or [square bracket] text left on any page.

## Accessibility: usable by everyone
- [ ] Press the Tab key from the top of each page. You can reach every link and button, in a sensible order, and you can always see where you are (a visible outline).
- [ ] A "skip to content" link appears when you first press Tab.
- [ ] Text and background colours pass the WCAG AA contrast check (use a free contrast checker on your main text and button colours).
- [ ] Menus, buttons and form fields are real buttons, links and fields, not pictures of them.
- [ ] Tap targets are big enough to press with a thumb on a phone.
- [ ] A friendly 404 page exists and links back to the home page.

## Speed: images
- [ ] Photos are WebP files, not huge JPG or PNG files.
- [ ] Each image has a width and height and a smaller version for phones (srcset).
- [ ] Images below the first screen load lazily. The main hero image does not.
- [ ] No video or heavy effect slows the first screen.

## SEO: be found in search
- [ ] Each main topic has one hub page that answers it completely. Any smaller spoke pages answer one real customer question each and link back to the hub.
- [ ] Each page targets one main phrase, and that phrase is in the title, the H1, the address (URL) and the first paragraph.
- [ ] 03-site/sitemap.xml lists every public page.
- [ ] 03-site/robots.txt does not block the site by accident (no line that says Disallow: / for everyone).
- [ ] No page has a noindex tag by accident.
- [ ] Every page has a canonical link with its own full https address. No GitHub practice address is left on any page.
- [ ] http, and the other form of your address (with or without www), lead to your one main address.
- [ ] A favicon, made from your logo, shows in the browser tab.
- [ ] Lighthouse check run in PageSpeed Insights on your phone view. Fix the largest problem the tool names. Do not chase a perfect score. Google says Core Web Vitals are used by its ranking systems, but a good score does not guarantee a good position.

## AEO: be quoted as an answer
- [ ] The FAQ page has real customer questions as headings. The answer is the first sentence under each.
- [ ] FAQ markup matches the visible questions and answers word for word.
- [ ] Facts customers ask about (price range, hours, area, how to order) are in plain text on the page, not only in images.
- [ ] Each page has an answer paragraph right under the H1: two or three plain sentences that sum up the page.
- [ ] Each section makes sense on its own. AI tools often quote one section without the rest of the page.
- [ ] Name your business, area and service in full instead of "we" or "it", at least once in each section.
- [ ] One idea per sentence. If a sentence needs two reads, make it simpler.
- [ ] Each main topic is covered from several angles (price, how to order, area, common worries), because AI tools split one question into many smaller searches.

## GEO: be trusted and cited by AI tools
- [ ] The home page has Organisation or LocalBusiness markup with your real name, address, phone and logo.
- [ ] Every page has markup for everything on it that has a type (service, FAQ, article, a named person), not one generic block.
- [ ] The About page says plainly who you are, where you are and what you do. Real credentials only. Facts about the business are enough. Naming a person is optional, and only if they agreed.
- [ ] Each main page shows at least one true thing only your business can say: a real job, how you do the work, your own number or your own photo.
- [ ] Reviews on your site are real, and the customer agreed.
- [ ] Any health, money or legal claim names an official source and links to it.
- [ ] Articles show a true date. "Last updated" changes only when the content changed.
- [ ] Links to your own social pages are in your business markup (sameAs).
- [ ] No claim such as "best" or "leading" without proof you can show.
- [ ] Your facts match on your Google Business Profile and social pages.
- [ ] Decide on purpose whether AI crawlers may read your site, and say so in robots.txt. Do not leave it to accident. Look for a Disallow line under the names of AI crawlers, such as GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot or Google-Extended. Names change, so check each AI company's page.
- [ ] Open your live address/robots.txt, not just the file in 03-site. Some hosting plans add their own rules or have a setting that blocks AI crawlers. If your live file differs from yours, ask your hosting support.
- [ ] Optional: an llms.txt file with a short factual summary. No effect is promised.

## After you publish
- [ ] The padlock shows and the address starts with https on every page. If not, tell your hosting support.
- [ ] Run Google's Rich Results Test on the home page, a service page and the About page. Check the FAQ page in the Schema Markup Validator (validator.schema.org), because Google's test no longer reads FAQ markup.
- [ ] Add the site to Google Search Console and submit the sitemap (step 19).
- [ ] Ask five real customer questions to ChatGPT, Gemini, Perplexity and Claude. Write down which mention you. Repeat every 4 weeks. This is an observation, not a guarantee.
- [ ] Compare your main page with two local competitors once a month. Take ideas, never their words.
- [ ] Ask new customers how they heard about you, and note it in your enquiry log.
- [ ] Check your business is named the same way on directories, review sites and your social pages. Answer real questions in community groups only where you can genuinely help. Never post fake or paid reviews.
- [ ] Every six months, check each page's facts are still true and update them. Never change a date only to make a page look new.
