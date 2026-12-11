# Prompt log: frontend layer (BA777, Team A05)

Tool: Claude (Anthropic), model Claude Opus 5.5, in one claude.ai chat, 5 to 9 December 2026. The same chat also used Claude in Chrome to edit and publish the Tableau Public workbook, and to create the GitHub repository and Vercel deployment.

Live site: https://ba777-a05-sephora-skincare.vercel.app · Code: https://github.com/taaseen-Ty/ba777-a05-sephora-skincare
Inputs given to the tool: our final notebook (`AO5_Sephora_Skincare_Analytics_v2`), the Q1–Q10 Tableau data workbook (`A05-Tableau-Data-Q1-Q10.xlsx`), our Tableau dashboard, a teammate's earlier draft page (`index.html`), and the two websites linked below for visual inspiration.

## Prompts (verbatim)

1. "okay so there's also a html we had to generate right"
2. "okay does this frontend have to embed the tableau viz?"
3. "but the project also requires a tableau dashboard seperately?"
4. "okay so drawing on the tableau vizualization and sephora's website, can you make an interactive frontend for me, is there a way for me to go in and edit the thing after you generate it and i want to add more vizualizations: https://www.sephora.com/ also take inspo from them i like their visual style: https://sundora.com.bd/?srsltid=AY6E9621ywyQ3xL648fCMnWZiAUIklA9rBWReIeMuuXpRZXZNGN0oOTy can you make one for me pls, take some time, thing it through and then generate one that i can twaek"

## What the tool did

- Compared the earlier draft with the final notebook. The draft used the old versions of Q1 and Q2, and its Q5 figure used average rather than median loves.
- Checked the syllabus for the frontend requirements.
- Built `index.html`: a single-file interactive site. Its chart data was generated directly from `A05-Tableau-Data-Q1-Q10.xlsx`, and its chart colors and types match our Tableau dashboard.
- Tested every question, tab and control in a headless browser at laptop, tablet and phone widths, in light and dark mode.

## How we checked it

Every chart value comes from the Excel export of our BigQuery outputs. The written findings were checked against the notebook text.

5. "i have a question can we make it a multipage html?"
6. "i think i want a seperate homepage and maybe we can group similar questions into seperate pages? what do you think? can we also have a chatbot they can ask questions from? let's brainstorm here build it later"
7. "i want more visuals, so can you make it using the white colors of sundora? can we also have a slideshow/carousel of popular brands and categories borrowing from sundora? what do u think, dont build yet"
8. "based on what i've described what can you build? will you need photos from me?"
9. "i want photos of the products, can you tell me how many brands i should aim for, and i'll search and send you the pictures"
10. "can you make the template now while i search for the photos thanks!"

## What the tool built (version 2)

- A multi-page site: a home page, four topic pages, category report cards, recommendations, and an About page.
- The questions are grouped by story: What's inside (Q1, Q9, Q10), Price & promotion (Q2, Q3, Q5), Popularity (Q4, Q7), Customers (Q6, Q8).
- A white, Sundora-inspired design, with a banner slider, a brand strip, category and brand carousels, and drawn product placeholders.
- New chart views:
  - Q1: with vs without dots
  - Q3: small slope charts
  - Q4: side-by-side lists
  - Q5: loves dots
  - Q6: skin-type dots
  - Q7: three-group dots
  - Q8: stacked bars
  - Q9: 100-square waffles
  - Q10: two ways to average
- A chatbot. On the published link it answers with Claude, using only our findings and tables. Elsewhere it falls back to scripted quick answers.

## Prompts for version 3 (single file)

11. "i can't have it as a single html if i want it multipage?"
12. "so i can use the whole thing from the index file right"
13. "so if i want photos integrated will i still be able to present from this same index file?"
14. "since it's a submission i'm not sure a folder is feasible, if i add photos will i need to submit those too?"
15. (uploaded 20 brand logos) "please convert it into a single file: here are the logos:"

## What the tool built (version 3)

- The same site as one self-contained `index.html`. The 8 pages became views inside the file, switched by the address after `#` (for example `#price` or `#q4`), so the Back button and direct links still work.
- The CSS, scripts and data are written into the file instead of loaded from separate files.
- The 20 brand logos we supplied were trimmed, converted to SVG or WebP, and packed into the file as text. They replace the text placeholders on the brand cards and in the home page's brand strip, and they turn white in dark mode.
- An "Image credits" list on the About page.

## Prompts for version 4 (embedded dashboard)

16. "can you go through the website here and tell me if we need to embed this into our site"
17. "if we have to embed the dashboard, can you work on it to match the design style of the html website pls"

## What the tool built (version 4)

- A Dashboard page that embeds our Tableau Public dashboard in an iframe, with a fallback link to open it on Tableau Public.
- In Tableau: Poppins font throughout (the closest available match to the site's Jost), and the site's blush band behind each page headline.

## Prompts for version 5 (a Tableau chart in every question)

18. "okay so what you need to do is embed every chart into the different pages rather than generate the visuals on the html since that's what everyone's doing so first tell me, can we replicate the main charts on tableau?"
19. "so keeping what we have already, would it still be a comprehensive site?"
20. "but one of the requirements is embedding the individual tableau charts into the pages, so i think we have to do it, can we update by adding those in"

## What the tool built (version 5)

- Two new Tableau worksheets for the questions that had no Tableau chart yet: Q5 (labels, with a dropdown to switch between loves, rating, % recommended and reviews per product) and Q6 (a skin type by category heatmap, with a measure dropdown and the shared "Choose a category" filter).
- Each worksheet now shows its own dropdowns and filters, so it stays interactive when embedded on its own.
- On the site, every question opens on a "Tableau" tab that embeds that question's worksheet from Tableau Public (Q7 has a second tab for its by-category follow-up). The site's own charts stay as extra tabs, each with a table view.
- The chatbot's scripted answers now match "What drives higher ratings?" to the main finding.

## Prompts for version 6 (Tableau only)

21. "thank u for the tweaks to the html, but can you remove the proprietary vizualizations and just keep the tableau"

## What the tool built (version 6)

- Every question now shows only its Tableau worksheet. The site's own drawn charts and their table views were removed.
- The home page's "rating gap by signal" chart became a plain list of the nine signals, each linking to its question.
- The category report cards list their numbers as text, and each category page embeds the Q3, Q6 and Q8 Tableau worksheets, filtered to that category through the "Choose a category" parameter in the link.

## Prompts for version 7 (logo sources)

22. "can you based on the workflow described here, help me with step 3 and 4 i have a github and vercel" (GitHub repo and Vercel deployment)
23. "wait so for the html file, can you list the official websites of all the brands with logos contained and just put those in the sources part of the html first pls then update the github"

24. "can you send me the github link (make it public pls) or just zip the project folder, your prompts ... also can you check the site opens in incognito?" (packaging for the team's Slack post)

## What the tool built (version 7)

- The About page's Image credits now list the official website of each of the 20 brands whose logo appears on the site.
- The site was put in a public GitHub repository for deployment on Vercel.

## Prompts for version 8 (final check, 9 December 2026)

25. "okay now do the final check, here's the notebook: pls make sure all project components are consistent, i.e dashboard and front end"
26. "can we just put the two questions in the existing pages on the dashboard please?"
27. "great revise it once more along with all the project materials due" (with the list of submission requirements: .ipynb file, dashboard screenshot, dashboard and website links, sources, prompts and project files)
28. "these have been done right? Fix or check before submitting" (a teammate's checklist, including a 10-chart limit for the dashboard), then "which one adds the least drop that one"

## What the tool built (version 8)

- Checked every number on the site and in Tableau against the final notebook's query outputs.
- Q8 now shows the notebook's hypotheses (fewer than 5% disagreement at every star rating) and the verdict "H₀ not rejected". Q5 now reports average loves per product (34,788 vs 24,953), as the notebook does. Spelling is American throughout.
- Q5 and Q6 were added to Tableau Page 1, so Page 1 covers Q1 to Q6 and Page 2 covers Q7 to Q10. Q5 was recolored to the dashboard's teal and taupe, and both pages now carry a data source note.
- The site's Dashboard page frame is taller to fit the new Page 1, and its intro describes the page buttons instead of sheet tabs.
- To meet the 10-chart limit, the Q7 main chart came off Page 2, since its 0.018-star result is already in the page subtitle. The by-category chart stays, retitled as Q7, and the site's Dashboard intro now refers to it as Q7.

