# BA777 Team A05: Sephora Skincare Analytics

Live site: https://ba777-a05-sephora-skincare.vercel.app

Tableau Public dashboard: https://public.tableau.com/app/profile/taaseen.islam/viz/BA777_A05_Sephora/Page1_Pricebrandandproductlabels

The site is one static file, `index.html`, deployed on Vercel. Notes on editing it follow.

# Skincare Analytics: the single-file site

Everything is in one file, `index.html`: all 8 pages, the embedded Tableau charts, the chatbot and the 20 brand logos. To open it, double-click it. It needs no installs and no other files, so you can submit it on its own. (Use an internet connection when presenting, so the Jost font loads. Without one, the site falls back to a plain font and still works.)

To edit it, open `index.html` in a code editor (VS Code is free). Save, then refresh the browser.

## How the pages work

The file holds every page and shows one at a time. The menu changes the part of the address after `#`:

| Address ends in | Page |
|---|---|
| `#home` (or nothing) | Home |
| `#inside`, `#price`, `#popularity`, `#customers` | The four topic pages |
| `#q1` to `#q10` | Jumps straight to that question |
| `#categories`, `#cat-sunscreen` (any category) | Category grid and report cards |
| `#dashboard` | The embedded Tableau Public dashboard |
| `#actions`, `#about`, `#team` | Recommendations, data and method, team |

So for a presentation you can open `index.html#price` to start on the price page, and the browser's Back button works as usual.

Every chart on the site is a Tableau Public worksheet embedded in the page: one per question (two for Q7), plus Q3, Q6 and Q8 filtered to each category on the category pages. They load from Tableau Public, so present with an internet connection. If you rename a worksheet in Tableau, its address changes: copy the new name from the worksheet's Tableau Public link into `tableauSheets` in `A.SITE`.

## What's inside the file

The file is laid out in this order, so search for these headings to find each part:

| Search for | What it is | Edit it? |
|---|---|---|
| `<style>` | Colours, fonts and layout. The colours are at the top, under `EDIT ME`. | For the look |
| `===== PHOTOS AND LOGOS` | Photo settings and image credits | Yes |
| `A.SITE`, `A.TOPICS`, `id: 'q1'` | **All the words, numbers and chart settings** (the main part to edit) | **Yes** |
| `===== LOGOS` | The 20 logos, packed as long `data:image/...` strings | Only to swap one |
| `SITE: builds the header` | Builds each page, search and the chatbot | Only to change a layout |

The other script blocks draw the illustrations and run the pages. You don't need to touch them.

## Logos and photos

The logos are packed into the file as text (`data:image/...` strings), which is why it works without an `img` folder. Each logo appears on its brand card and in the scrolling brand strip on the home page. In dark mode the logos turn white automatically.

- **To swap a logo:** convert the image to a data URI (search "image to base64 data URI converter", or send it to Claude), then paste it in place of that brand's string under `===== LOGOS`.
- **Product, category or banner photos:** these work the same way, under `A.PHOTOS` (`categories`, `hero`). Each photo adds to the file size, so keep them small (under about 200 KB each, WebP or JPG).
- **Credits:** add where every logo and photo came from to `credits:`. They show on the About page, and the syllabus requires every source to be listed.

## Changing words and numbers

Everything is near the top of `index.html`, in the first `<script>` block. Search the file (Ctrl+F or Cmd+F) for these:

| To change | Search for |
|---|---|
| Tableau link, embedded dashboard address (`tableauEmbed`), the Tableau worksheet for each question (`tableauSheets`), team, promo messages | `A.SITE` |
| Which questions go on which page, and the page intros | `A.TOPICS` |
| A question's text, verdict, finding, caveat or headline (the first `title` under `views`) | `id: 'q3'` (any question number) |
| Banner slides on the home page | `A.SLIDES` |
| Recommendation cards | `A.RECS` |
| Chatbot quick answers and suggested questions | `A.FAQ`, `A.CHIPS` |
| The numbers behind the chatbot, home page list and category cards | `const DATA` (one block per sheet of `A05-Tableau-Data-Q1-Q10.xlsx`) |
| Image credits on the About page, and each logo's official brand website | `credits:`, `logoSources:` |
| Brand logos | `===== LOGOS` |

## Changing a chart

The charts are made in Tableau, not in this file. To change one, edit the worksheet in Tableau Public and publish the workbook again: the site shows the new version automatically.

To swap which worksheet a question shows, change its entry in `tableauSheets` (in `A.SITE`). Each entry is `[tab name, worksheet name]`, and the worksheet name is the part of its Tableau Public link after `BA777_A05_Sephora/`. Give a question two entries to show two tabs, as Q7 does.

The headline above each chart comes from the first `title` in that question's `views` in `data.js`. (The rest of each `views` entry is left over from the site's earlier built-in charts and is no longer drawn.)

A typo such as a missing comma stops the whole page. To find the line, right-click → Inspect → Console.

## The chatbot

- **On the published claude.ai link:** it gives AI answers based only on your findings and tables. Each viewer approves it once.
- **In the downloaded file:** it uses the quick answers in `A.FAQ`. Each entry is a list of keywords (`k`), an answer (`a`) and a link (`l`). Add entries for questions you expect.

## Sources

**Data**

- nadyinky. *Sephora Products and Skincare Reviews.* Kaggle, 2023 (CC BY 4.0). https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews
- California Department of Public Health, California Safe Cosmetics Program. *Chemicals in Cosmetics.* data.ca.gov. https://data.ca.gov/dataset/chemicals-in-cosmetics
- All numbers come from the team's BigQuery analysis in `A05-Sephora-Skincare-Analytics.ipynb`; every chart is our Tableau Public workbook: https://public.tableau.com/app/profile/taaseen.islam/viz/BA777_A05_Sephora/Page1_Pricebrandandproductlabels

**Brand logos** (each from the brand's official website)

- alpyn beauty: https://alpynbeauty.com
- Benefit Cosmetics: https://www.benefitcosmetics.com
- CLINIQUE: https://www.clinique.com
- DAMDAM: https://damdamtokyo.com
- Dermalogica: https://www.dermalogica.com
- Dr. Lara Devgan Scientific Beauty: https://laradevganmd.com/shop
- Drunk Elephant: https://www.drunkelephant.com
- FaceGym: https://facegym.com
- fresh: https://www.fresh.com
- Glow Recipe: https://www.glowrecipe.com
- Jack Black: https://www.getjackblack.com
- LANEIGE: https://us.laneige.com
- MARA: https://themarabeauty.com
- Origins: https://www.origins.com
- Peter Thomas Roth: https://www.peterthomasroth.com
- ROSE INC: https://www.roseinc.com
- Tatcha: https://www.tatcha.com
- The Ordinary: https://theordinary.com
- The Outset: https://theoutset.com
- Youth To The People: https://www.youthtothepeople.com

The logos are trademarks of their respective owners, used only to identify the brands in our results.

**Font:** Jost, Google Fonts (SIL Open Font License). https://fonts.google.com/specimen/Jost

**Tools:** Claude (Anthropic), model Claude Opus 5.5, built the site; see `prompts.md`. Hosted on Vercel from this GitHub repository.

This is a student project. It is not affiliated with or endorsed by Sephora or any brand shown.
