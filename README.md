# CS0011-Final-Project-PHG-Neighborhoods
Final group project for course CS0011 where we analyze various datasets regarding neighborhoods around the city of Pittsburgh PA to come to a conclusion on which neighborhood is best for our metric of choice.

**Team Name:** Pittsburgh Explorers
**Canvas Group:** [Final Project Group #]

**Final Presentation Notebook:** [`group_final_notebook_v2.ipynb`](group_final_notebook_v2.ipynb)

| Member | Email | Submetric | Notebook |
|---|---|---|---|
| Colin Hansen | colinhansen0@gmail.com | Walkability | `colin/colin_notebook.ipynb` |
| Venus Chen | [EMAIL] | Sports courts and rinks | `venus/venus_notebook.ipynb` |
| Riswanth Haris Sundaresh Babu | RIS350@pitt.edu | Playground equipment | `riswanth/[NOTEBOOK NAME].ipynb` |
| Rahul Basnet | rahulbasnet634@gmail.com | Drinking fountains | `rahul/rahul_notebook.ipynb` |

### Walkability Contribution
- **Team Member:** Colin Hansen — `colinhansen0@gmail.com` (`colin/colin_notebook.ipynb`)
- **Datasets Used:**
  - [Sidewalk to Street "Walkability" Ratio (`colin/sidewalkstreetratioupload.csv`)](https://data.wprdc.org/dataset/sidewalk-to-street-walkability-ratio) — Total sidewalk and street length for every census block group in Allegheny County (2021), with trails, crosswalks, highways, and alleys excluded. Used to calculate a sidewalk-to-street ratio for each Pittsburgh neighborhood, where a higher ratio means more walkable.
  - [2010 Census Block Groups (`colin/2010NeighborhoodBlocks.csv`)](https://data.wprdc.org/dataset/2010-census-block-groups) — City of Pittsburgh list of every census block group and the neighborhood it belongs to. Used to match the walkability data to all 90 Pittsburgh neighborhoods.
  - **Result:** Bedford Dwellings has the highest sidewalk-to-street ratio (6.6), followed by Allegheny Center (3.2) and Northview Heights (2.7).

### Sports Courts and Rinks Contribution
- **Team Member:** Venus Chen ([venus/venus_notebook.ipynb](venus/venus_notebook.ipynb))
- **Dataset:** [City of Pittsburgh Courts and Rinks](https://data.wprdc.org/dataset/city-of-pittsburgh-courts) from WPRDC. The source CSV is in `venus/city_courts_rinks.csv` (downloaded November 29, 2026).
- **My metric:** The number of recorded courts and rinks in each neighborhood, counting each facility ID once. Records marked inactive are excluded; 17 with an unknown status are included. Counts are converted to percentile scores using `rank(method="average", pct=True) * 100`, rounded to one decimal, matching Colin's ranking method. Tied counts get the same score; the lowest score is not necessarily 0.
- **Result:** Squirrel Hill South has the most facilities (26), followed by Highland Park (20) and Hazelwood (10). This is the result for my metric, not the group's final ranking.
- **Files:** The notebook, source data, and `sports_courts_by_neighborhood.csv` are together in `venus/`. The results CSV has `neighborhood`, `sports_court_count`, and `sports_court_score` for all 90 city neighborhoods and can be joined using `neighborhood`. The 27 neighborhoods without matching inventory records have a recorded count of 0. The neighborhood list comes from `colin/2010NeighborhoodBlocks.csv`, excluding Mount Oliver Borough. Before combining, Colin's scores should also be recalculated without that borough so all metrics use the same city neighborhood list.
- **Running it:** Open the notebook and run all cells with Python, pandas, and matplotlib. It works from either the repository root or the `venus/` folder and uses the included data, so no download is needed.

### Drinking Fountains Contribution
- **Team Member:** Rahul Basnet — `rahulbasnet634@gmail.com` (`rahul/rahul_notebook.ipynb`)
- **Dataset Used:** [City of Pittsburgh Water Features](https://data.wprdc.org/dataset/fe7cfb11-9f33-4590-a5ee-04419f3f974a/resource/513290a6-2bac-4e41-8029-354cbda6a7b7/download/data.csv) (`rahul/data.csv`) — A list of public water features in Pittsburgh. I used it to count the active drinking fountains in each neighborhood.
- **Result:** Squirrel Hill South has the most, with 14 active drinking fountains.

### Playground Equipment Contribution
**Team Member:** Riswanth Haris Sundaresh Babu  - `RIS350@pitt.edu` (`Riswanth/PittsburghPlaygroundAnalysis.ipynb`)
- **Dataset:** [Playground Equipment](https://data.wprdc.org/dataset/playground-equipment) - City Of Pittsburgh list of public playground equipment in nearby neighborhoods. Used for data analysis in PittsburghPlaygroundAnalysis.ipynb
- **My metric:** A weighted score out of 68 points, which combines the 3 different ranked categories
1. **Equipment Count (50% weight):** Total number of playground equipments in each neighborhood. ('(68 - rank + 1) * 0.5').
2. **Equipment Variety (30% weight):** Number of distinct equipment categories out of 8.
3. **ADA Accessibility (20% weight)** Proportion of a each neighborhoods playground equipment that is ADA accessible.

- **Result:**
  1. Squirrel Hill South ranks 1st with 60.6 points. ranking first in equipments category and the variety of equipments.
  2. Elliott ranks 2nd overall, with its best performance in ADA accessibility and Number of overall equipments.
  3. South Side Slopes ranks third overall with its best performance in number of equipments.
- **Files:** The data is in `playgroundequipment.csv`. The Analysis is completed in `Riswanth/PittsburghPlaygroundAnalysis.ipynb`. This dataset consists of 68 pittsburgh neighborhoods, and ranks them based on playground equipments.
- **Running it:** Open notebook and run cells from top to bottom.