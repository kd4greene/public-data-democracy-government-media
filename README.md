# Who Votes, Who Governs, What We Pay: Public Data on Democracy, Government & Media

Four public datasets, four questions about how democracy, government, and media actually work.

📓 [Analysis notebook](public_data_analysis.ipynb)

| Question | Dataset | Finding |
|---|---|---|
| **What drives turnout in Philadelphia?** | City of Philadelphia, 26 elections (2015–2024) | The *type* of election: about **66%** of registered voters turn out for presidential generals, 50% for midterms, about 25% for municipal elections and primaries, and **9%** for specials |
| **Which California counties vote once registered?** | CA Dept. of Public Health voter indicators, 58 counties (2016, 2018) | Turnout among registered voters ranged from **46% (Imperial) to 81% (Marin)** in 2018 and was moderately higher where registration was higher (r ≈ 0.4); it fell in 56 of 58 counties from 2016 to 2018 |
| **Is state & local government becoming more diverse?** | EEOC EEO-4, full-time state & local employees (2005–2021) | People of color rose from **31.8% to 39.0%** of the workforce, but men remain about **14 points** more likely than women to earn in the top salary bands |
| **Is streaming getting more expensive?** | Price history for 10 services (2011–2024) | **16 price increases, zero cuts.** Apple TV+ and Disney+ doubled their prices within about four years of launch |

## Why these questions
Each dataset was chosen for a real audience: election officials and registration nonprofits (where to focus turnout outreach), public-sector equity researchers (who government employs and at what pay), and media companies and consumers (where streaming prices are heading).

## Data (`data/`)
- `philadelphia_turnout.csv`: City of Philadelphia registration and turnout by election
- `california_registration_turnout.csv`: statewide and county rows from the California Department of Public Health voter registration/participation indicator
- `eeo4_state_local_govt_national.csv`: national full-time counts from the EEOC EEO-4 State and Local Government survey
- `streaming_prices.csv`: monthly standard-plan prices for 10 streaming services

**Skills:** public-data analysis · data cleaning · descriptive statistics · correlation · data visualization · policy-relevant storytelling

<sub>Datasets selected for AI for Leaders (DX699), M.S. in Data Science and Artificial Intelligence, Boston University.</sub>
