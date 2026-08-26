# Content-Based Movie Recommendation System 🎬

A machine learning-based movie recommendation engine built with Python. This project uses content-based filtering to recommend movies that are similar to a user's search, based on movie metadata such as genres, keywords, cast, and crew.

## Overview

This system analyzes the text data of movies to find similarities. If a user searches for a specific movie (e.g., *The Dark Knight*), the engine analyzes the tags of that movie and recommends the top 5 most mathematically similar movies using **Natural Language Processing (NLP)** and **Cosine Similarity**.

## Dataset

The project utilizes the [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) from Kaggle, which includes two CSV files:
*   `tmdb_5000_movies.csv`: Contains movie details like overview, budget, genres, and keywords.
*   `tmdb_5000_credits.csv`: Contains cast and crew information.

## Technologies Used

*   **Python 3.x**
*   **Pandas & NumPy:** For data manipulation and cleaning.
*   **Scikit-Learn:** For text vectorization (`CountVectorizer`) and calculating distances (`cosine_similarity`).
*   **Ast module:** For safely evaluating stringified lists/dictionaries in the dataset.
*   **Pickle:** For saving the model and dataframe for deployment.

## How It Works (Project Workflow)

1.  **Data Extraction & Merging:** Merges the `movies` and `credits` datasets based on the movie title.
2.  **Feature Selection:** Filters the dataset down to the most relevant columns for building a recommendation model: `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, and `crew`.
3.  **Data Preprocessing:**
    *   Parses stringified JSON arrays into Python lists using `ast.literal_eval`.
    *   Extracts the names of genres and keywords.
    *   Extracts the top 3 actors from the `cast` column.
    *   Extracts only the Director from the `crew` column.
    *   Removes spaces from all names and tags (e.g., "Science Fiction" becomes "ScienceFiction") so the model doesn't confuse similar first names (like *Chris* Evans and *Chris* Hemsworth).
4.  **Tag Creation:** Concatenates `overview`, `genres`, `keywords`, `cast`, and `crew` into a single `tags` column representing the entire metadata of a movie.
5.  **Text Vectorization:** Converts the text tags into numerical vectors using Scikit-Learn's `CountVectorizer`, strictly extracting the top 5,000 most common words and ignoring English stop words.
6.  **Cosine Similarity:** Calculates the cosine distance between the vectors of all movies. A higher similarity score means the movies are closer in context.

## Usage

Once the notebook is run, it exposes a `recommend()` function. Pass any movie title present in the dataset, and it will return the 5 most similar movies.

```python
# Example
recommend('Gandhi')

# Expected Output:
# Gandhi, My Father
# The Wind That Shakes the Barley
# A Passage to India
# Guiana 1838
# Ramanujan
