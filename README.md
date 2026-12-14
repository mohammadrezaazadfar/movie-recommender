# Movie Recommendation System

A Python project exploring three movie recommendation approaches and a hybrid model:

- **Content-Based Filtering:** builds a user taste profile from movie genres and release years.
- **Collaborative Filtering:** identifies users with similar rating patterns using Pearson correlation.
- **Hybrid Recommendation:** combines normalized content-based and collaborative scores.
- **Popularity Baseline:** provides a simple benchmark for comparison.

The notebooks use pandas and NumPy for data processing and scikit-learn for train/test splitting. They are organized as a learning and experimentation project, not as a production recommendation service.

## Repository structure

```text
Movie-Recommendation-System/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   ├── 01_Content_Based.ipynb
│   ├── 02_Collaborative_Filtering.ipynb
│   └── 03_Hybrid_Recommender.ipynb
└── artifacts/
    └── .gitkeep
```

## Dataset

The notebooks expect two CSV files in the `data/` directory:

### `movies.csv`

Required columns:

| Column | Description |
|---|---|
| `movieId` | Unique movie identifier |
| `title` | Movie title, usually including the release year in parentheses |
| `genres` | Movie genres separated by `|` |

### `ratings_sample.csv`

Required columns:

| Column | Description |
|---|---|
| `userId` | User identifier |
| `movieId` | Movie identifier matching `movies.csv` |
| `rating` | User rating on the dataset's rating scale |
| `timestamp` | Rating timestamp |

The ratings file can be a sample of a MovieLens ratings dataset, provided that it preserves the columns and ID relationships above. The dataset files are not included in this repository. Add them locally under `data/`; do not commit large or restricted dataset files unless you have checked their license and redistribution terms.

## Setup

Python 3.10 or newer is recommended.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open the notebooks from the `notebooks/` directory. Their relative data paths assume that the notebook's working directory is `notebooks/`.

## Recommended run order

1. **`01_Content_Based.ipynb`**  
   Cleans the movie metadata, builds a genre profile, scores candidate movies, and saves the example content-based scores to `artifacts/content_recommendations.pkl`.

2. **`02_Collaborative_Filtering.ipynb`**  
   Explores user-user similarity and collaborative ranking. Its optional final integration section loads the artifact created by the first notebook, so run notebook 01 before that section.

3. **`03_Hybrid_Recommender.ipynb`**  
   Compares popularity, content-based, collaborative, and hybrid recommendations. It selects the hybrid weight on validation users and evaluates the selected weight on a separate test group.

Run each notebook from top to bottom. If you change data or configuration, restart the kernel and run all cells again.

## Evaluation

The hybrid notebook reports:

- **Precision@K:** the fraction of the top-K recommendations that are relevant.
- **Recall@K:** the fraction of relevant held-out movies that appear in the top-K recommendations.

A movie is considered relevant when its held-out rating is greater than or equal to the `LIKED` threshold configured in the notebook. The hybrid weight `alpha` is selected using validation users; final performance is then reported on separate test users.

The evaluation is an offline experiment. Results depend on the dataset sample, user selection, random seed, rating threshold, and model settings. The notebooks should be rerun on the intended dataset before quoting numerical results.

## Important implementation notes

- The hybrid notebook excludes its sampled validation and test users from the reference ratings used by the popularity and collaborative models, preventing their held-out ratings from entering the neighbour pool.
- The collaborative notebook is an exploratory implementation. Its weighted-rating aggregation is intentionally simpler than more advanced neighborhood methods and can be improved by accounting for user rating baselines and normalizing by the total similarity weight.
- Content-based recommendations are limited by the available metadata, primarily genres and release years.
- The notebooks clear saved cell outputs in the repository copy. Run them locally to regenerate tables and charts.

## Future improvements

- Compare user-based and item-based collaborative filtering.
- Normalize collaborative scores using similarity-weighted deviations from each user's mean rating.
- Add metadata such as cast, director, tags, and plot descriptions.
- Evaluate with additional metrics such as MAP@K, NDCG@K, and coverage.
- Add cross-validation and confidence intervals.
- Package the recommendation functions into a reusable Python module.

## License and dataset notice

No dataset is bundled with this repository. Check the dataset provider's terms before downloading, using, or redistributing any data. Add a project license only after deciding which license you want to apply to your own code.
