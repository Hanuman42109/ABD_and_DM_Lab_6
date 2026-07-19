# Lab 6: Association Rule Mining with Apriori and FP-Growth

## Purpose

This lab explores **association rule mining** - a core unsupervised technique for discovering relationships between items in transactional data. The goals were to:

- Prepare and clean a transactional dataset for market basket analysis.
- Mine **frequent itemsets** using both the **Apriori** and **FP-Growth** algorithms.
- Generate **association rules** and evaluate them using **support**, **confidence**, and **lift**.
- Use **Seaborn** visualizations (bar plots, heatmaps, scatter plots) to interpret the mined patterns.
- Compare the two algorithms in terms of speed and output, and reflect on the practical challenges of association rule mining.

## Dataset

**Movies and TV Show Purchases Dataset** (Kaggle) - provided as `tv_shows_and_movies_sample.json`, a catalog of 1,401 movies and TV shows (scraped from Amazon Prime Video listings) with fields including `genre`, `streaming_on`, `cast_and_crew`, `type` (Movie/TV Show), `imdb_rating`, and more.

**Important adaptation:** despite the dataset's name, this file is a **title-level catalog**, not a per-user purchase log - each row is one movie/show, not a transaction of multiple items bought together by a customer. To apply market basket analysis faithfully to what the data actually contains, the notebook reframes the transaction unit as:

> **Each title = one transaction. Its genre tags = the items in that transaction.**

For example, a title labeled `"Comedy, Documentary"` becomes the transaction
`{Comedy, Documentary}`. This preserves the spirit of association rule mining
(finding items that frequently co-occur) using the real structure of the data.

An alternative was considered - using `cast_and_crew` (actors/directors) as the items, to mine "who frequently collaborates with whom." This was rejected: the sample contains 13,146 distinct people across only 1,401 titles, and the vast majority appear in exactly one title, making cross-title co-occurrence far too sparse to yield meaningful rules at this sample size. Genres (only 25 distinct values, ~1.7 per title, 926 titles with 2+ genres) were the tractable and meaningful choice.

## Note

Running **Kernel → Restart & Run All** in the notebook regenerates the entire
`screenshots/` folder automatically - no manual screenshotting is required.

## Key Insights

- **Most common genres**: `Drama` (37% of titles), `Documentary` (23%), `Comedy` (21%), and `Action & Adventure` (15%) dominate the catalog - expected, since these are broad umbrella genres applied across many unrelated titles.
- **Genre co-occurrence heatmap**: Related genre pairs (e.g., `Comedy`/`Drama`, `Action & Adventure`/`Thriller`) showed visibly higher co-occurrence counts than unrelated pairs, confirming the heatmap is a useful quick-scan tool for spotting candidate associations before formal rule mining.
- **Frequent itemsets (Apriori vs. FP-Growth)**: Both algorithms returned the **exact same 22 frequent itemsets** at `min_support = 0.02`, confirming both compute the same exact definition of "frequent" - they differ only in *how* they search, not *what* they find.
- **Runtime**: On this dataset (~1,300 titles, 25 distinct genres), both algorithms ran in a few milliseconds, so the speed difference was minor - the item space is simply too small for Apriori's candidate-generation overhead to show. The gap would widen substantially on a larger item space (e.g., mining on individual cast members instead of 25 genre tags) or at a lower support threshold.
- **Strongest association rule**: `Biography → Documentary` with **lift ≈ 3.34** (support 0.021, confidence 0.76) - biography titles are tagged as documentaries far more often than chance alone would predict, reflecting a real content-labeling convention. Other notable itemsets included `Comedy + Drama`, `Drama + Romance`, and `Action & Adventure + Drama`.
- **High confidence ≠ strong association**: Rules involving very common genres (e.g., `Romance → Drama`, `Crime → Drama`) had solid confidence (0.41–0.53) but lift much closer to 1, since `Drama` is applied so broadly across the catalog that its consequent probability is high regardless of the antecedent. Filtering on **lift in addition to confidence** was essential to separate genuinely meaningful genre pairings from ones driven mostly by `Drama`'s overall popularity.

## Challenges and Decisions

1. **Dataset doesn't match its name** - "Movies and TV Show *Purchases* Dataset" implies per-user purchase transactions, but the provided file is a title-level catalog with no user or order identifiers. Resolved by reframing the transaction unit as *"one title = one transaction, its genre tags = the items,"* which is faithful to the data while preserving genuine market-basket semantics.
2. **Cast/crew considered and rejected as the item space** - initially explored using `cast_and_crew` as items (the most literal "who worked with whom" interpretation), but with 13,146 distinct people across only 1,401 titles, almost everyone appears in exactly one title. Cross-title co-occurrence would be almost entirely support-0, so no meaningful rules could be mined. Genres were used instead.
3. **Malformed / stringified fields** - `cast_and_crew` is stored as a Python-repr string of a list of dicts (not valid JSON) rather than a proper nested structure, and several fields (`country`, `content_rating`) were frequently empty. Careful null-handling was needed during cleaning (e.g., dropping the 78 titles with no genre info before building transactions).
4. **Wide/plot-unfriendly itemset objects** - `mlxtend` represents itemsets and rule antecedents/consequents as `frozenset` objects, which aren't directly plot-friendly. These were converted to comma-joined strings before building any Seaborn visualization or table.
5. **Distinguishing strong vs. trivial rules** - rules involving very common genres (Drama, Comedy) can have high confidence purely because the consequent genre is applied broadly across the catalog. Filtering on **confidence ≥ 0.6 and lift ≥ 2.0** was used to surface the genuinely distinctive genre pairings rather than trivially popular ones.

## How to Run

1.**Clone the repository**

```bash
   git clone https://github.com/Hanuman42109/ABD_and_DM_Lab_6
   cd ABD_and_DM_Lab_6
```

2.**Create and activate a virtual environment**

```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac/Linux
```

3.**Install dependencies**

```bash
   pip install pandas numpy matplotlib seaborn mlxtend dataframe_image scikit-learn scipy ipykernel
```

4.**Open in VS Code**

- Open the project folder in VS Code
- Press `Ctrl+Shift+P` → **Python: Select Interpreter** → choose `venv`
- Open `ABD_and_DM_Lab_6.ipynb`
- Click **Run All**
