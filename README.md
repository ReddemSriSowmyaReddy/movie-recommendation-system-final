# Movie Recommendation System
Content-based recommender using TF-IDF and cosine similarity on movie overviews, genres and taglines.

## Run
1. `pip install -r requirements.txt`
2. Put `movies_metadata.csv` (from Kaggle's "The Movies Dataset") in this folder.
3. Run `movie_recommendation_system.ipynb`.

## Usage
```python
recommend('Toy Story', n=10)
```
