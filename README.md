#  Reproducible Data Analysis

Hey, this is a small data analysis project i did in quarto (R). everything lives in one `.qmd` file that renders to a pdf. i'm pushing it here mostly so i have a clean copy, and in case someone wants to look at the code or the plots.

## whats inside

- `hw4_3_analysis.qmd` — the main quarto file, all the code + writeup
- `hw4_3_analysis.pdf` — the rendered pdf (final output)
- `images/` — the plots from the pdf, pulled out as pngs so you can see them without opening the pdf

## the three things i worked on

**1. busiest airports (2020–2025)** — scraped wikipedia for passenger traffic at 6 airports (ATL, FRA, PKX, LAX, DXB, HND), tidied it, made a table + line chart. you can see the covid dip in 2020–21 and the recovery after.

![airports](images/fig1-busiest-airports.png)

**2. monte carlo integration** — estimated the integral of a weibull pdf by throwing random points in a box and counting how many land under the curve. ran it at n = 10, 100, 1000, 10000 to show how the estimate converges.

![monte carlo](images/fig2-monte-carlo.png)

**3. planning + prompting genAI** — took the same dataset (calcium levels in women over 4 years) and gave chatgpt two prompts: one with a proper plan, one super generic. the point was to show how much prompt quality matters.

plan-informed (clean, on-point):

![calcium line](images/fig3-calcium-line-plot.png)

generic prompt (not wrong, just not useful):

![calcium boxplot](images/fig4-calcium-boxplot.png)

## if you want to re-render it

you'll need R + quarto + these packages: `rvest`, `dplyr`, `tidyr`, `stringr`, `ggplot2`, `scales`, `knitr`, `kableExtra`. then just:

```
quarto render hw4_3_analysis.qmd
```

the airports section pulls live data from wikipedia so you need internet. the calcium section uses synthetic data (the real `calcium.csv` isn't in the repo).

## note

this was a course assignment, so the writing inside the pdf is more formal than this readme. the readme is just me.

— Rushi- rdp5362@psu.edu
