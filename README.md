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
- **Team Member:** Venus Chen (`venus_notebook.ipynb`)
- **Dataset Used:** [City of Pittsburgh Courts and Rinks](https://data.wprdc.org/dataset/city-of-pittsburgh-courts), published by the City of Pittsburgh through WPRDC. The included `city_courts_rinks.csv` snapshot was retrieved November 29, 2026 and contains 246 facility records.
- **Metric:** Number of distinct recorded court/rink facility IDs per neighborhood after removing missing IDs/neighborhoods, duplicate IDs, and explicitly inactive records. The 17 records with an unspecified status remain included; the measure is recorded facilities, not verified currently open facilities.
- **Result:** Squirrel Hill South leads with 26 facilities, followed by Highland Park (20) and Hazelwood (10). This is the winner for this metric only, not the combined group ranking.
- **Run:** Open `venus_notebook.ipynb` in Jupyter with Python, pandas, and matplotlib, and run all cells from the repository root. The local CSV makes the analysis reproducible without a network connection.
- **Group integration:** Merge `sports_courts_by_neighborhood.csv` on `neighborhood`; `sports_court_count` is the raw count. It contains 63 observed neighborhoods. Missing neighborhoods have no matching records in this dataset, which is not proof of no real-world courts. Set any zero-fill or scaling rules explicitly when combining metrics.
