# Consumer Behavioral Patterns in Clickstream Data

**Author:** Jianna Wong | **Course:** Data 512 | **Project:** Final Project

## Abstract

**Background:** Online retailers record every click, but clickstream data without purchase records is rarely analyzed beyond descriptive statistics. **Objective:** To characterize shopper behavior at an online maternity clothing retailer by (RQ1) identifying session archetypes, (RQ2) testing whether a product's screen position relates to when it is clicked, and (RQ3) describing which categories and colors draw the most clicks. **Methods:** We analyzed 165,474 clicks from 24,026 sessions (April to August 2008; UCI Machine Learning Repository, CC BY 4.0). After separating 5,042 single-click sessions (21.0%), we applied K-means clustering (k = 3) to standardized session features for the remaining 18,984 sessions, with Ward clustering as a robustness check. Position effects were tested with chi-square and Kruskal-Wallis tests, and category and color attention was described with a chi-square goodness-of-fit test and clicks per distinct product. **Results:** Three session profiles emerged: focused (37.7%), exploratory (33.7%; 15.1 clicks on average, 36.9% sale clicks), and price-driven (28.6%; 72.6% of clicks on below-average prices), but separation was weak (silhouette = 0.158). Early clicks favored the top-left position (24.5% of clicks 1-2 vs. 19.7% of later clicks; chi-square = 553.02, p < 0.001), although the effect was small (Cramér's V ≈ 0.06). Trousers received the most clicks (49,742; 30.1%; goodness-of-fit chi-square = 2,261.26, p < 0.001); per product, Trousers (1,157) and Skirts (1,130) led and Sale (473, across 82 products) was lowest. Black and blue accounted for about 36% of clicks. **Conclusions:** Browsing sessions show soft behavioral tendencies, a modest top-left advantage for early clicks, and clear category and color preferences. Because the data contain no purchases and come from one 2008 retailer, results describe browsing, not buying, and should be validated with newer, multi-retailer data and layout experiments.

## Links to relevant resources

**Data and data provider**
- [Dataset page (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping): CSV download (`e-shop clothing 2008.csv`) and `e-shop clothing 2008 data description.txt`
- [Dataset DOI: 10.24432/C5QK7X](https://doi.org/10.24432/C5QK7X)
- [UCI Machine Learning Repository home](https://archive.ics.uci.edu/)
- [UCI donation policy](https://archive.ics.uci.edu/contribute/donation) (licensing and removal of personal information)
- [UCI privacy notice](https://uci-ics-mlr-prod.aws.uci.edu/privacy)

**License**
- [CC BY 4.0 license deed](https://creativecommons.org/licenses/by/4.0/)
- [CC BY 4.0 full legal code](https://creativecommons.org/licenses/by/4.0/legalcode)


## Repository contents

| File | Description |
|---|---|
| `Final-Project.ipynb` | Full report and analysis notebook (code, figures, findings) |
| `Data_512_Presentation_fixed.pptx` | 3-minute presentation slides with speaker notes |
| `README.md` | This file |

## How to run

1. Download the dataset (see links above) and keep the folder and file names as shown.
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
   ```
3. Open `Final-Project.ipynb` in Jupyter and run all cells from top to bottom. Random seeds are fixed (`random_state=42`) for the clustering and PCA steps.


## References

- Buscher, G., Cutrell, E., & Morris, M. R. (2009). What do you see when you're surfing? *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems*, 21-30. https://doi.org/10.1145/1518701.1518705
- Łapczyński, M., & Białowąs, S. (2013). Discovering patterns of users' behaviour in an e-shop - Comparison of consumer buying behaviours in Poland and other European countries. *Studia Ekonomiczne*, 151, 144-153.
- Łapczyński, M., & Białowąs, S. (2013). *Clickstream Data for Online Shopping* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5QK7X
- Nielsen, J. (2006, April 16). F-shaped pattern for reading web content (original study). Nielsen Norman Group. https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/
- Sismeiro, C., & Bucklin, R. E. (2004). Modeling purchase behavior at an e-commerce web site: A task-completion approach. *Journal of Marketing Research, 41*(3), 306-323.
