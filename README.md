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
- Layouts and themes created with custom CSS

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

``` bash
.
├── _freeze/                     # Stored results of each post's code, so the site renders without re-running it
├── data/                        # Datasets used in the analytics projects
├── docs/                        # Rendered HTML site output for GitHub Pages
├── posts/                       # All analytics blog posts (Quarto .qmd files)
├── styles.css                   # Custom CSS theme for the entire portfolio
├── main-banner.jpg              # Banner image for the homepage
├── index.qmd                    # Portfolio home page
├── about.qmd                    # About me page
├── _meta.html                   # Additional HTML metadata and custom tags
├── _quarto.yml                  # Site configuration
└── README.md                    # You are here
```

## 🎨 Custom Styling

This site uses a custom CSS theme created from scratch.

Key features include:

- soft green palette for headings and accents
- redesigned navigation and callouts
- typography that supports long form analytics writing
- consistent styling across plots, tables, and metadata
- You can view and reuse the theme in styles.css.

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
commit the updated `docs/` along with your changes.

## 🤝 Collaboration Notes

Some projects began as university group assignments.

I expanded and rewrote the analysis for public presentation.

## 📫 Contact

If you want to talk about analytics, visualisation, or collaboration:

Email: <jyo.aswale@gmail.com>
