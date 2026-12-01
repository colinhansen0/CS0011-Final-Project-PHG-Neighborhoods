# CS0011-Final-Project-PHG-Neighborhoods
Final group project for course CS0011 where we analyze various datasets regarding neighborhoods around the city of Pittsburgh PA to come to a conclusion on which neighborhood is best for our metric of choice.

Requirements:
  A Readme that contains:
  Team name
  Team members and their email addresses
  Description and links to the datasets used
  A one sentence overview of your repository, meant for someone who is not familiar with the project

### Drinking Fountains Contribution
- **Team Member:** Rahul Basnet — `rahulbasnet634@gmail.com` (`rahul_notebook.ipynb`)
- **Dataset Used:** [City of Pittsburgh Water Features (`data.csv`)](https://data.wprdc.org/dataset/fe7cfb11-9f33-4590-a5ee-04419f3f974a/resource/513290a6-2bac-4e41-8029-354cbda6a7b7/download/data.csv) — Water fountains, spray fountains and other assets which provide water for public use. Source: City of Pittsburgh Water Features (288 public water features across 67 Pittsburgh neighborhoods, filtered to active drinking fountains for outdoor recreation).

### Walkability Contribution
- **Team Member:** Colin Hansen — `colinhansen0@gmail.com` (`colin/colin_notebook.ipynb`)
- **Datasets Used:**
  - [Sidewalk to Street "Walkability" Ratio (`colin/sidewalkstreetratioupload.csv`)](https://data.wprdc.org/dataset/sidewalk-to-street-walkability-ratio) — Total sidewalk and street length for every census block group in Allegheny County (2021), with trails, crosswalks, highways, and alleys excluded. Used to calculate a sidewalk-to-street ratio for each Pittsburgh neighborhood, where a higher ratio means more walkable.
  - [2010 Census Block Groups (`colin/2010NeighborhoodBlocks.csv`)](https://data.wprdc.org/dataset/2010-census-block-groups) — City of Pittsburgh list of every census block group and the neighborhood it belongs to. Used to match the walkability data to all 90 Pittsburgh neighborhoods.

### Sports Courts and Rinks Contribution
- **Team Member:** Venus Chen ([venus/venus_notebook.ipynb](venus/venus_notebook.ipynb))
- **Dataset:** [City of Pittsburgh Courts and Rinks](https://data.wprdc.org/dataset/city-of-pittsburgh-courts) from WPRDC. The source CSV is in `venus/city_courts_rinks.csv` (downloaded November 29, 2026).
- **My metric:** The number of recorded courts and rinks in each neighborhood, counting each facility ID once. Records marked inactive are excluded; 17 with an unknown status are included. Counts are converted to percentile scores using `rank(method="average", pct=True) * 100`, rounded to one decimal, matching Colin's ranking method. Tied counts get the same score; the lowest score is not necessarily 0.
- **Result:** Squirrel Hill South has the most facilities (26), followed by Highland Park (20) and Hazelwood (10). This is the result for my metric, not the group's final ranking.
- **Files:** The notebook, source data, and `sports_courts_by_neighborhood.csv` are together in `venus/`. The results CSV has `neighborhood`, `sports_court_count`, and `sports_court_score` for all 90 city neighborhoods and can be joined using `neighborhood`. The 27 neighborhoods without matching inventory records have a recorded count of 0. The neighborhood list comes from `colin/2010NeighborhoodBlocks.csv`, excluding Mount Oliver Borough. Before combining, Colin's scores should also be recalculated without that borough so all metrics use the same city neighborhood list.
- **Running it:** Open the notebook and run all cells with Python, pandas, and matplotlib. It works from either the repository root or the `venus/` folder and uses the included data, so no download is needed.
