# Modeling Flu Season in Texas

An SIR model (susceptible, infected, recovered) of how the flu spreads through three age groups in Texas, and which group it hits the hardest.

This was a group project with two classmates for a mathematical modeling class at San Diego State University. The write-up is on [my portfolio](https://james-hagerman.github.io/2026-12-11-Modeling-Flu-In-Texas/).

![SIR model results by age group](images/sir-results.png)

## Results

| Age group | Infection rate (beta, per week) | Cases hospitalized | Cases that die |
|---|---|---|---|
| 0-49 | 1.01 | 0.27% | 0.011% |
| 50-64 | 1.35 | 0.50% | 0.064% |
| 65+ | 0.50 | 4.23% | 0.81% |

Ages 65 and older are infected the least but have the most hospitalizations and deaths.

| Statewide, 2024-25 season | Peak week | Total infected |
|---|---|---|
| Weekly model | 32 | 16.1 million |
| Differential equations | 29 | 10.0 million |
| Data | 30 | 4.8 million |

Both models get the timing close but predict 2 to 3 times too many infections. They assume nobody is immune at the start, leave out vaccination, and keep the infection rate the same all season.

![Differential equation model compared to the data](images/ode-fit.png)

## How it works

1. **Explore the data:** compare cases, hospitalizations, deaths, and vaccination by age group.
2. **Fit the rates:** use linear regression to find the infection, hospitalization, and death rates.
3. **Weekly SIR model:** step through the season one week at a time, with all age groups sharing the same pool of infected people.
4. **Differential equation model:** solve the SIR equations with `odeint` and fit them to the 2024-25 season with `curve_fit`.

## Run it

```
pip install -r requirements.txt
jupyter lab texas_flu_sir_model.ipynb
```

Run the cells from top to bottom. Some cells also save their charts as PNG files next to the notebook. The rates in the differential equation model by age group can change by a few hundredths between runs.

## Data

The files in `ProjectData/texas/cleaned` have one row per week, starting in October 2016. There is one file for each age group and one for the whole state.

| Column | Meaning | Source |
|---|---|---|
| `cases`, `deaths` | Estimates for the whole US, scaled down to Texas and spread across the weeks | [CDC flu burden](https://www.cdc.gov/flu-burden/php/about/index.html) |
| `currently_infected` | People sick that week, calculated from `cases` and a 6-day illness | Calculated |
| `hospitalizations` | Reported flu admissions. The age groups only start in October 2024 | [CDC NHSN](https://www.cdc.gov/nhsn/) |
| `vaccinated` | Running total for the season | [CDC FluVaxView](https://www.cdc.gov/fluvaxview/) |
| `population` | One value per season | [US Census Bureau](https://www.census.gov/programs-surveys/popest.html) |

These files are already cleaned. The code that prepared them from the raw downloads is not included.
