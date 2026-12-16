README
================
Jyovika Aswale
2026-12-16

# Jyovika Aswale: Analytics Portfolio

This repository contains a curated collection of data analysis projects
written in R and Python and published through Quarto. Each project
focuses on clear statistical reasoning, polished visualisation, and
insights that connect data to real decision making.

I use this portfolio to demonstrate my approach to analysis:

- Start with exploration, understand how the data behaves, choose
  suitable models, test assumptions, communicate uncertainty, and
  present results in a way that anyone can understand.

## 🔍 What You Will Find Here

#### Data Analysis and Modelling

- Causal inference: difference-in-differences, fixed effects and event
  studies
- Distribution fitting
- Simulation and bootstrapping
- Regression and sensitivity analysis
- Hypothesis testing and confidence interval estimation
- Exploratory data analysis with tidy workflows
- Entity resolution and fuzzy matching on messy real-world records
- Rule-based red-flag screening for financial crime, with pandas

#### Visualisation and Communication

- ggplot2 graphics designed for clarity
- Diagnostic plots that show how models behave
- Interactive dashboards built with R Shiny
- Story driven blog posts published through Quarto
- A custom CSS design on top of Quarto, with one colour palette shared
  by the charts and tables

#### Reproducible Workflows

- Each project is built in Quarto
- Code, data, and results stay together
- The repository contains all supporting scripts and assets needed to
  rebuild the site

## 📂 Featured Projects

#### 1. Do Fast Pit Stops Win F1 Races or Is It Just Hype?

An R powered exploration of Formula 1 data

- Skills: correlation, regression, bootstrapping, data wrangling

- Highlights:

  - Cleaning and transforming multi season F1 datasets

  - Measuring the impact of a single second lost in the pit lane

  - Sensitivity analysis to compare team performance

  - Custom colour palettes and visual styling

- Blog: [read it on my
  website](https://jyovika.github.io/jyovika-analytics-portfolio/posts/f1/f1.html)

#### 2. How Busy Are Melbourne’s CBD Crossings?

A statistical deep dive into pedestrian flow

- Skills: distribution fitting, bootstrapping, model diagnostics,
  visualisation

- Highlights:

  - Normal, Lognormal, and Gamma modelling

  - Bootstrap simulation for percentile estimation

  - Engineering style decision analysis based on traffic thresholds

  - Revenue estimation using binomial proportion confidence intervals

- Blog: [read it on my
  website](https://jyovika.github.io/jyovika-analytics-portfolio/posts/pedestrian/pedestrian.html)

#### 3. Did Closing Police Station Counters Increase Crime in Victoria?

A causal analysis of Victoria Police’s 2023-24 reception hour cuts

- Skills: difference-in-differences, fixed effects regression, event
  studies, Poisson models

- Highlights:

  - Panel of recorded crime for all 79 Victorian local government areas,
    2017 to 2026

  - Treatment group built by mapping 43 stations with reduced hours to
    their local government areas

  - Event-study check of the parallel trends assumption, reported
    honestly where it is imperfect

  - Separate estimates by offence type, with burglary the only clear
    change

- Blog: [read it on my
  website](https://jyovika.github.io/jyovika-analytics-portfolio/posts/police_closure/police_station_closure.html)

#### 4. Who Actually Turns Up? Measuring Member Engagement from Event Registrations

An industry placement case study for a South Australian peak body for
professional educator associations

- Skills: data cleaning, fuzzy matching and entity resolution,
  engagement modelling, R Shiny dashboards

- Highlights:

  - Eight overlapping ticketing exports (34,037 rows) cleaned into
    11,890 registrations across 184 events

  - Person-level identity matching with Jaro-Winkler fuzzy matching and
    hierarchical clustering, cutting 6,282 identities to 4,249

  - A simple four-tier engagement model that agreed with staff records
    (rank correlations of 0.91 to 0.92)

  - A five-tab Shiny dashboard that recalculates every measure for any
    year

- Blog: [read it on my
  website](https://jyovika.github.io/jyovika-analytics-portfolio/posts/member-engagement/member_engagement.html)

#### 5. Screening PPP Loans for Fraud Red Flags

A Python triage of US Paycheck Protection Program loans of \$150,000 and
over

- Skills: Python (pandas, matplotlib), red-flag design, risk scoring,
  data cleaning, financial crime analysis

- Highlights:

  - 968,524 loans from the US Small Business Administration’s public
    data, scored against red flags based on the program’s rules

  - A top tier of 6,228 loans, charged off at 13.4% against 1.7% for
    unflagged loans

  - Red flags that did not predict charge-offs, such as shared
    addresses, reported alongside those that did

  - A lender case study, checked against a congressional report and a
    federal settlement

- Blog: [read it on my
  website](https://jyovika.github.io/jyovika-analytics-portfolio/posts/ppp-fraud/ppp_fraud.html)

## 🗂️ What Is in the Repository

``` bash
.
├── index.qmd                    # Home page: introduction, featured post, recent posts, tools
├── blog.qmd                     # Writing page: every post, with category filters
├── about.qmd                    # About page: experience, education, skills
├── Jyovika_Aswale_CV.pdf        # CV linked from the menu
├── posts/                       # One folder per post (Quarto .qmd files)
│   └── _metadata.yml            # Settings shared by every post
├── styles.css                   # The site's design; colours and fonts are set at the top
├── _quarto.yml                  # Site settings: menu, footer, base theme
├── _meta.html                   # Extra tags added to every page
├── data/                        # Datasets used in the posts
├── _freeze/                     # Stored results of each post's code, so the site renders without re-running it
├── docs/                        # The built site, served by GitHub Pages
├── profile.jpg                  # Photo on the home and About pages
├── main-banner.jpg              # Image shown when the Writing page is shared
└── README.Rmd                   # Source for README.md, which you are reading
```

## 🎨 Design

The site was redesigned in December 2026. It is built with Quarto and
its Flatly theme, with my own CSS on top.

- Sage background, white cards with dark outlines and solid shadows, and
  marigold for highlights
- A marker stroke that sweeps across a post’s title on hover, and a
  highlight that follows the mouse across buttons, the menu and the
  filters
- One muted palette for charts and tables: slate, sage and sand. The F1
  team chart is the exception, with a colour for each team
- Layouts that adapt to phones, a visible outline for keyboard users,
  and reduced motion on the home, Writing and About pages for people who
  ask for it

To change the look of the site, edit the colours, font and corner sizes
in the `:root` block at the top of `styles.css`. Chart colours are set
in each post’s code.

## 🌐 View the Live Portfolio

The full site is deployed on GitHub Pages:

👉 <https://jyovika.github.io/jyovika-analytics-portfolio>

## 🔧 How to Build Locally

If you want to render the full site:

Install [Quarto](https://quarto.org) and these R packages:

``` r
install.packages(c("tidyverse", "MASS", "boot", "broom", "here", "rsample",
                   "scales", "readxl", "fixest", "kableExtra", "knitr"))
```

The PPP post runs on Python and needs these packages:

``` bash
pip install jupyter pandas matplotlib tabulate
```

Its data file is too large for GitHub. The site renders from stored
results without it, but to re-run the post, download
`public_150k_plus_240930.csv` from the [SBA’s PPP
dataset](https://data.sba.gov/dataset/ppp-foia) into `data/ppp/`.

Then, from the project folder:

``` bash
quarto render
```

The site is written to `docs/`, which GitHub Pages serves directly, so
commit the updated `docs/` and `_freeze/` along with your changes.

Rendering the whole site reuses the stored results. To re-run one post’s
code, render that post by itself:

``` bash
quarto render posts/f1/f1.qmd
```

If you run this from a terminal, set a UTF-8 locale first
(`export LC_ALL=en_US.UTF-8`). Without it, R can sort names differently,
which slightly changes the F1 bootstrap figures.

## ✍️ Adding a Post

- Create a folder in `posts/` with a `.qmd` file that has a `title`,
  `description`, `date`, `categories` and `image`.
- The post then appears on the Writing page and among the recent posts
  on the home page.
- To make it the large featured post, move the `featured: true` line
  from the current one to the new one.

## 🤝 Collaboration Notes

Some projects began as university group assignments.

I expanded and rewrote the analysis for public presentation.

## 📫 Contact

If you want to talk about analytics, visualisation, or collaboration:

Email: <jyo.aswale@gmail.com>
