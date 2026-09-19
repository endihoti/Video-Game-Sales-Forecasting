
# Video Game Sales Forecasting & Regional Market Analysis (Ice Online Store)

## Project Overview
This integrated analytical case study evaluates historical global video game sales data up to **December 2016** for the online store **Ice**. The primary objective is to identify key drivers of video game commercial success, analyze platform lifecycles and regional preferences, and build a data-driven sales prognosis to plan advertising campaigns for **2017**.

The analysis spans data cleaning, global and platform-specific trend analysis, correlation studies between critic/user scores and revenue, creation of regional user profiles (**NA**, **EU**, **JP**), and statistical hypothesis testing.

---

## Technical Highlights & Key Methodologies

* **Data Preprocessing & Cleaning:**
  * Standardized column headers to lowercase (`snake_case`).
  * Processed missing values across scores and ESRB ratings, explicitly handling `"TBD"` (To Be Determined) values by treating them as missing numerical values (`NaN`).
  * Converted data types (`year_of_release` to integer, `user_score` to float).
  * Calculated global total revenue per title across all regions (`na_sales`, `eu_sales`, `jp_sales`, `other_sales`).
* **Platform Lifecycle & Relevant Period Selection:**
  * Analyzed sales distributions across platforms over time to calculate average platform lifespans (~10-11 years, with active peak growth lasting ~4-5 years).
  * Filtered data to an isolated **relevant period (2013–2016)** to eliminate outdated market trends and accurately forecast 2017 platform dynamics.
  * Evaluated leading and growing platforms (**PS4**, **Xbox One**, **3DS**).
* **Correlation & Genre Analysis:**
  * Generated scatter plots and Pearson correlation metrics to evaluate the impact of `critic_score` and `user_score` on sales. Identified that critic scores show moderate positive correlation with sales, while user scores have weaker correlation.
  * Plotted box plots across platforms to evaluate mean vs. median sales distributions and identified high-performing genres (**Action**, **Shooter**, **Role-Playing**, **Sports**).
* **Regional User Profiling (NA, EU, JP):**
  * Determined Top-5 platforms and Top-5 genres for North America, Europe, and Japan, identifying unique regional preferences (e.g., handheld **3DS** dominance and local RPG popularity in Japan vs. home console dominance in NA/EU).
  * Analyzed the impact of **ESRB ratings** (`E`, `M`, `T`, `E10+`) on regional sales, noting the significance of unrated titles in the Japanese market.
* **Statistical Hypothesis Testing ($\alpha = 0.05$):**
  * **Hypothesis 1:** Tested whether average user ratings for **Xbox One** and **PC** platforms are equal using an Independent Two-Sample $t$-test (`scipy.stats.ttest_ind`).
  * **Hypothesis 2:** Tested whether average user ratings for the **Action** and **Sports** genres differ using a Two-Sample $t$-test.

---

## Dataset Overview

Dataset source: `/datasets/games.csv`

| Feature | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Title of the video game |
| `platform` | Categorical | Gaming system platform (e.g., PS4, XOne, 3DS, PC) |
| `year_of_release` | Integer | Release year |
| `genre` | Categorical | Game genre classification |
| `na_sales` | Continuous | Sales in North America (USD millions) |
| `eu_sales` | Continuous | Sales in Europe (USD millions) |
| `jp_sales` | Continuous | Sales in Japan (USD millions) |
| `other_sales` | Continuous | Sales in rest of world (USD millions) |
| `critic_score` | Continuous | Score from industry critics (Max 100) |
| `user_score` | Continuous | Score from players (Max 10) |
| `rating` | Categorical | ESRB age rating (e.g., Everyone, Mature, Teen) |

---

## Key Results & Business Recommendations

| Regional Market | Top Platform | Top Genre | ESRB Rating Impact |
| :--- | :---: | :---: | :--- |
| **North America (NA)** | PS4 / XOne | Action / Shooter | **M (Mature)** rated games lead revenue |
| **Europe (EU)** | PS4 | Action / Shooter | **M (Mature)** rated games lead revenue |
| **Japan (JP)** | 3DS | Role-Playing (RPG) | **Unrated/Local** and **E (Everyone)** titles lead |

* **Statistical Tests:**
  * **Xbox One vs. PC User Scores:** Failed to reject $H_0$ ($p$-value $> 0.05$) — Average user ratings between Xbox One and PC show no statistically significant difference.
  * **Action vs. Sports User Scores:** Rejected $H_0$ ($p$-value $< 0.05$) — Average user ratings between Action and Sports genres differ significantly.

> **2017 Advertising Campaign Strategy:** Focus the 2017 marketing budget on **PS4** and **Xbox One** in NA and EU markets with emphasis on **Shooter** and **Action** genres. For the Japanese market, allocate resources toward handheld platforms (**Nintendo 3DS**) and **Role-Playing (RPG)** titles.

---

## Project Structure

```text
├── main.ipynb            # Complete Jupyter notebook with data cleaning, EDA, regional profiles, and hypothesis testing
├── README.md             # Project documentation and summary
└── /datasets/
    └── games.csv         # Ice store global video games dataset
