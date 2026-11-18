# Did the F1 Cost Cap Level the Playing Field?
**Regulatory Policy and Market Parity in Formula 1 (2010–2025)**

![Python](https://img.shields.io/badge/Python-3.13-blue) ![pandas](https://img.shields.io/badge/pandas-2.2-150458) ![SciPy](https://img.shields.io/badge/SciPy-Welch%20t--test-8CAAE6) ![Matplotlib](https://img.shields.io/badge/Matplotlib-charts-orange)

> **In one line:** I analyzed 16 seasons of Formula 1 results to test whether the 2021 budget cap made the championship more competitive. The answer is *a little, in some places*, and the result depends on how you measure it.

<!-- Add your strongest chart here (export it from the notebook into an /images folder) -->
<!-- ![Top-two points share before vs after the cost cap](images/cr2_pre_post.png) -->

---

## Key Findings

| Metric | Pre-cap (2010–2020) | Post-cap (2021–2025) | What it means |
|---|---|---|---|
| **Top-two teams' points share (CR2)** | 54.72% | 52.14% | The top teams' grip loosened slightly, but the change is **not statistically significant** (Welch t = −1.215, p = 0.245) |
| **Midfield share (P4–P7)** | 24.71% | 26.16% | Midfield teams won a bigger slice of the points |
| **Effective number of competitive teams** | 4.83 | 4.92 | Across the whole field, balance barely moved |

- **More teams reached the podium** after the cap, but the number of teams **winning races** barely changed.
- **The results are sensitive to how you set up the comparison.** The "Big Three" (Ferrari, Mercedes, Red Bull) result reverses when 2025 is excluded, and a shorter pre-cap baseline (2014–2020) changes the CR2 result.

## Business Question
**Did limiting spending help more F1 teams compete near the front?**

F1 introduced a $145M spending cap in 2021 ($140M in 2022, $135M from 2023). This analysis matters to three audiences:
- **Regulators** deciding whether the cap is working
- **Teams** setting realistic performance targets
- **Sponsors** choosing which teams to partner with

## Recommendations
1. **Regulators:** look at several competition measures before changing the rules. A single headline number can mislead.
2. **Teams:** benchmark against relevant peers, such as the midfield group, rather than the overall leader.
3. **Sponsors:** look at rising midfield contenders, which are gaining share and reaching podiums more often.

**Limitation:** with only five post-cap seasons and other rule changes happening at the same time (e.g., the 2022 car regulations), the cap's effect can't be fully isolated.

## Data
- **Source:** [F1DB](https://github.com/f1db/f1db), pinned release `v2026.15.1` (CC BY 4.0)
- **Scope:** 2010–2025, with 11 pre-cap and 5 post-cap seasons. The incomplete 2026 season is excluded.
- **Tables joined:** constructor standings, constructors, seasons, races, race results (27,000+ race-result rows)
- **Reproducible:** the notebook downloads the data automatically and checks it against a SHA-256 checksum

## Methods
- **Data cleaning and validation:** null audits, duplicate checks, many-to-one join checks with unchanged row counts, and a documented fix for the 2018 Force India duplicate entry
- **Metrics:** points share, CR2 concentration, midfield share, Big Three share, championship margin, and the effective number of competitors (inverse Herfindahl index)
- **Statistics:** two-sided Welch t-tests (unequal variances), treating each season as one observation
- **Robustness checks:** an alternative 2014–2020 baseline, plus leave-one-year-out tests on the post-cap seasons

**Tools:** Python, pandas, NumPy, SciPy, Matplotlib, Jupyter/Google Colab

## My Role
<!-- Edit this to describe exactly what YOU did. Example: -->
Team project for BA780 at Boston University Questrom (Team B05). I worked on **[e.g., data cleaning and join validation / the sensitivity analysis / charts / the recommendations section]**.

**Team:** Adrian Marcell, Ashwin Pillanda Ravindra, Jenniffer Hierro Cruz, Saleha Hassan Alvi

## How to Run
1. Open `B05-F1-Cost-Cap.ipynb` in Jupyter or [Google Colab](https://colab.research.google.com/).
2. Run all cells. The notebook needs internet access to download the F1DB data.

---

**Saleha Hassan Alvi**, M.S. Business Analytics, Boston University Questrom School of Business
[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · [Email](mailto:YOUR-EMAIL)
