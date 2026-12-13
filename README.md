# The Oversaturation of Isekai in Anime

A human-centered analysis of the isekai genre using MyAnimeList (MAL) data.

**Authors:** Henry Shi and Daniel Yan · University of Washington, MSDS Data 512, Fall 2026 · Final project (A7)

## Abstract

*Isekai* ("another world") anime are often described as both low in quality and oversaturated, two claims that are frequently run together. We tested them separately using title-level records from MyAnimeList (MAL), a large community site where users list and score anime (snapshot of 30,852 records, most recently updated 2026-12-03). We asked (1) whether isekai are scored lower than other genres and (2) whether audience interest has kept pace with isekai production. For (1), we studied 4,440 TV anime with at least 1,000 scoring users (278 tagged `Isekai`), comparing genre mean scores with bootstrap confidence intervals, fitting linear regressions of title score on an isekai indicator and controls, and screening isekai titles for outliers. For (2), we compared isekai's share of TV releases with its share of list users for titles released in the same seasons.

Isekai ranks 50th of 68 genres by mean score (7.01, against a median genre of 7.12). Its unweighted mean is statistically indistinguishable from that of other TV anime (difference -0.03 points, 95% CI -0.11 to +0.05), although it is 0.17 points lower (CI -0.32 to -0.03) when titles are weighted by their number of scorers. After controlling for era, source material, age rating, episode count and popularity, isekai scores 0.15 points lower (CI -0.23 to -0.08) than comparable titles. Only 2 of 278 isekai titles are outliers, and removing them does not change the results. Isekai's share of TV releases rose from under 2% (2000-2014) to about 12% (2025-2026). Its share of audience interest exceeded its share of releases in every period studied, but the ratio between the two fell from 3.3 (2015-2019) to about 1.3 (2025-2026), a recent figure affected by titles still accumulating users.

Within the MAL community, the data give only weak support to "isekai is bad" and do not show production outrunning audience interest, although the margin is narrowing. These results are observational and describe MAL users, not all anime viewers.

## Research questions

1. **Are isekai scored lower than other genres according to MAL users?** (a) Where does isekai fall among genres? (b) What outliers exist within isekai?
2. **Has audience demand kept pace with the rate of isekai production?**

## Repository contents

| Path | Contents |
|---|---|
| [`isekai_analysis.ipynb`](isekai_analysis.ipynb) | **Main deliverable:** the written report and all analysis code |
| [`documents/Final Report.pdf`](documents/Final%20Report.pdf) | PDF of the executed report notebook |
| [`scripts/data-retrieval.ipynb`](scripts/data-retrieval.ipynb) | Supplementary notebook that collects the data from the MAL API |
| `data/` | Where the data files are created. They are not distributed with the repository (see [Data](#data)) |
| [`outputs/figures/`](outputs/figures) | The five figures produced by the report notebook |
| [`outputs/tables/`](outputs/tables) | 14 CSV files of results produced by the report notebook |
| [`documents/Project Proposal+Plan.pdf`](documents/Project%20Proposal+Plan.pdf) | The proposal and plan the report builds on |
| [`documents/Final Presentation.pptx`](documents/Final%20Presentation.pptx), [PDF](documents/FinalPresentation_HenryShi+DanielYan.pdf) | Presentation slides |
| [`requirements.txt`](requirements.txt) | Python packages needed by both notebooks |
| [`LICENSE`](LICENSE) | License for this repository's code |

## How to reproduce

The pipeline is `scripts/data-retrieval.ipynb` → `data/` → `isekai_analysis.ipynb` → `outputs/`.

**1. Install the dependencies** (from the repository root):

```bash
pip install -r requirements.txt
```

**2. Get a MAL API client ID** by registering an application at [myanimelist.net/apiconfig](https://myanimelist.net/apiconfig). Create a file named `.env` in the repository root containing:

```
MAL_CLIENT_ID=your_client_id
```

`.env` is listed in `.gitignore`. Do not commit it.

**3. Collect the data.** Open `scripts/data-retrieval.ipynb` and run all cells:

```bash
jupyter notebook scripts/data-retrieval.ipynb
```

* **Input:** your client ID and the MAL API.
* **Output:** `data/mal_anime.jsonl` (one raw JSON record per line) and `data/mal_anime.parquet` (flattened table).
* The notebook uses paths relative to `scripts/`, which is where Jupyter runs it by default.
* A full collection makes more than 30,000 requests with a 0.5-second pause between them, so it takes several hours. An interrupted run can be restarted and skips records already saved. It does not refresh them.

**4. Run the analysis** from the repository root, using *Restart & Run All*:

```bash
jupyter notebook isekai_analysis.ipynb
```

The notebook reads `data/mal_anime.parquet` and rewrites `outputs/`. It stops with an explanatory message if the file is missing.

**What will and will not match.** Random operations use a fixed seed (512), so running all cells in order on the same data reproduces the same numbers. MAL scores and list counts change continually, so a newly collected snapshot will give somewhat different numbers from those in the report.

## Data

### Source and terms of use

* **Provider:** [MyAnimeList](https://myanimelist.net/), through the official [MAL API v2](https://myanimelist.net/apiconfig/references/api/v2).
* **Terms:** [MAL API License Agreement](https://myanimelist.net/static/apiagreement.html), [MAL Terms of Use](https://myanimelist.net/about/terms_of_use) and [MAL Privacy Policy](https://myanimelist.net/about/privacy_policy).
* **License:** the data has no open license. The API License Agreement permits free personal, educational and open-source use, requires written authorization for commercial use, and prohibits scraping outside the API, storing users' personal information and making the data available to third parties without authorization.
* **Why the data is not included:** because of the restriction on making it available to third parties, the current version of this repository contains the collection code instead of the data.
* **Use in this project:** educational and non-commercial. We analyze title-level aggregates only, never user profiles or personal lists.
* **Why MAL:** it has a large user base and receives much more traffic than [AniList](https://anilist.co/) ([Similarweb comparison](https://www.similarweb.com/website/myanimelist.net/vs/anilist.co/#overview)).

### Snapshot used in the report

30,852 records and 44 columns, collected through 2026-12-03. A record is one anime title (a TV season, film, special and so on).

### Fields in `data/mal_anime.parquet`

Nested objects are flattened into underscore-joined column names, and list-valued fields are stored as arrays. Field definitions follow the [API documentation](https://myanimelist.net/apiconfig/references/api/v2).

| Columns | Description |
|---|---|
| `id`, `title`, `alternative_titles_synonyms`, `alternative_titles_en`, `alternative_titles_ja` | MAL identifier and titles |
| `media_type`, `status`, `source`, `rating`, `nsfw` | Format (TV, movie, OVA and so on), airing status, source material, age rating, content flag |
| `start_date`, `end_date`, `start_season_year`, `start_season_season`, `broadcast_day_of_the_week`, `broadcast_start_time` | Release information. Dates are text because some are partial (for example `2005`) |
| `num_episodes`, `average_episode_duration` | Episode count and average episode length in seconds |
| `mean`, `rank`, `popularity` | Mean user score (1-10), score rank, popularity rank |
| `num_scoring_users`, `num_list_users` | Users who scored the title, and users who have it on their list (including "plan to watch") |
| `genres`, `studios` | Lists of names. Isekai is identified by the `Isekai` entry in `genres` |
| `statistics_status_watching`, `..._completed`, `..._on_hold`, `..._dropped`, `..._plan_to_watch`, `statistics_num_list_users` | List users by watch status |
| `related_anime`, `related_anime_relation_types`, `related_manga`, `related_manga_relation_types` | Related titles (IDs and relation types). The manga columns are empty in this snapshot |
| `recommendations`, `recommendations_counts` | Recommended title IDs and how many users recommended each |
| `synopsis`, `background`, `main_picture_medium`, `main_picture_large`, `pictures` | Descriptive text and image links |
| `created_at`, `updated_at` | When the MAL record was created and last updated (UTC) |

## Output files

All tables are in `outputs/tables/`. "Members" and "list users" mean the same thing.

| File | Contents |
|---|---|
| `sample_attrition.csv` | Titles and isekai titles remaining after each filter |
| `score_spread_by_scorer_count.csv` | Mean and standard deviation of scores by number of scorers |
| `genre_mean_scores.csv` | Mean score per genre, unweighted and weighted by scorers, with 95% intervals (`u_lo`/`u_hi`, `w_lo`/`w_hi`) and ranks |
| `isekai_vs_rest_raw_difference.csv` | Isekai against all other titles, before adjustment |
| `regression_isekai_coefficient.csv` | Isekai coefficient in the three regression models |
| `regression_full_model3.csv` | All coefficients of the full model |
| `regression_threshold_sensitivity.csv` | Isekai coefficient at different minimum scorer counts |
| `regression_outlier_refits.csv` | Isekai coefficient with outliers removed |
| `isekai_outliers.csv` | Isekai titles flagged as outliers and the rules that flagged them |
| `isekai_share_by_season.csv` | Release and interest shares per season (`season_t` is the year plus 0, 0.25, 0.5 or 0.75 for winter, spring, summer or fall) |
| `isekai_share_by_period.csv` | The same shares aggregated into periods |
| `isekai_share_by_period_analysis_sample.csv` | The period shares restricted to the regression sample's titles |
| `list_users_per_title_by_period.csv` | Median and mean list users per title |
| `list_users_concentration_by_period.csv` | How concentrated list users are in the most-listed titles |

The figures in `outputs/figures/` show (1) score against number of scorers, (2) genre mean scores, (3) regression diagnostics, (4) isekai outliers and (5) release share against interest share by season.

## Limitations

* MAL users are self-selected enthusiasts, so the results do not describe all anime viewers.
* "Isekai" is MAL's own genre tag. Other databases and fans may classify titles differently.
* The analysis is observational and reports associations, not causes.
* MAL records no budget or production-schedule information.
* List-user counts measure interest, not enjoyment, and recent seasons are still accumulating them.

Section 11 of the report discusses these and other limitations.

## License

The code in this repository is released under the [MIT License](LICENSE) ([license text at the Open Source Initiative](https://opensource.org/license/mit)). This license does not cover data obtained from MyAnimeList, which remains subject to the MAL terms above.

## Related resources cited in the report

* [Forbes: one in five Americans now watches anime](https://www.forbes.com/sites/robsalkowitz/2026/05/26/one-in-5-americans-now-watches-anime-according-to-new-global-survey/)
* [The roots of isekai](https://merlinsmusings.com/2021/02/18/the-roots-of-isekai/)
* [2021 academic survey of isekai manga](https://iopn.library.illinois.edu/journals/jams/article/view/808)
* [The literary history and significance of isekai](https://www.expostmag.com/post/the-literary-history-and-significance-of-isekai)
* [2020 master's capstone on isekai](https://repository.usfca.edu/capstone/1009/)
* [Ashoka University Anime Club essay on isekai](https://anime-ashoka.medium.com/trapped-in-another-world-of-bad-writing-my-rant-on-why-most-isekai-suck-and-the-one-that-doesnt-34a3675119bb)
* [Kadokawa cites reliance on isekai as a cause of declining profitability](https://automaton-media.com/en/news/kadokawa-cites-excessive-reliance-on-the-isekai-genre-as-one-of-the-major-causes-of-the-decline-in-profitability-in-its-domestic-publishing-business/)
* [Japanese TV anime viewing data](https://0115765.com/archives/188224)
* [Carnegie Mellon capstone on MAL scores and popularity](https://stat.cmu.edu/capstoneresearch/spring2023/315files_s23/team7.html)
