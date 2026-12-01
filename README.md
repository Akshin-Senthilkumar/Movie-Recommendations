# Movie Recommendations

A content-based movie recommender: type in a movie you like, get 30 similar movies back. The whole system is one notebook, `Untitled0.ipynb`.

## Dataset

TMDB movie data, 4,803 movies, loaded from `movies.csv`. The CSV is not committed to this repo; the notebook reads it from `/content/movies.csv` (a Google Colab path), so upload the file to your Colab session or change the path before running.

## Approach

1. Keep five text features per movie: `genres`, `keywords`, `tagline`, `cast`, `director`.
2. Replace missing values with empty strings, then concatenate the five features into a single string per movie.
3. Vectorize the combined text with `TfidfVectorizer` and compute pairwise `cosine_similarity`, giving a 4,803 x 4,803 similarity matrix.
4. Fuzzy-match the user's input against every title with `difflib.get_close_matches`, so typos and partial titles still resolve to a real movie.
5. Sort all movies by similarity to the matched title and print the top 30.

## Example

Input: `Iron man` (fuzzy-matched to "Iron Man")

Top suggestions:

1. Iron Man
2. Iron Man 2
3. Iron Man 3
4. Avengers: Age of Ultron
5. The Avengers

(The input movie itself ranks first because its similarity to itself is 1.0.)

## How to run

1. Open `Untitled0.ipynb` in Google Colab or Jupyter.
2. Make `movies.csv` available at `/content/movies.csv`, or edit the path in the load cell.
3. Run the cells top to bottom and type a movie title when prompted.

Dependencies: numpy, pandas, scikit-learn. (`difflib` is in the Python standard library.)
