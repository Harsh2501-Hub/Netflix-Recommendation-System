# Netflix Recommendation System

A content-based recommendation system that suggests similar Netflix movies and TV shows using **TF-IDF** and **cosine similarity**.

## Features
- Cleans and explores the Netflix titles dataset.
- Uses title metadata such as genre, director, cast, country, and description.
- Finds similar titles using cosine similarity.
- Compares weighted TF-IDF recommendations with plain TF-IDF and a random baseline.
- Saves the trained model using Joblib.

## Dataset
Download `netflix_titles.csv` from [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) and place it in the same folder as the notebook.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib, and Jupyter Notebook.

## How to Run

1. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
   ```

2. Keep `netflix_titles.csv` in the project folder.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Netflix_Recommendation.ipynb` and run all cells.

## Example

```python
recommend_movies("Stranger Things")
```

The function returns similar titles with their type, genres, and similarity scores.

## Output
The notebook saves the trained recommendation model as:

`netflix_recommender_model.joblib`

## Project Structure

```text
Netflix-Recommendation/
├── Netflix_Recommendation.ipynb
├── netflix_titles.csv
├── netflix_recommender_model.joblib
└── README.md
```

## Note
Recommendations are based on catalogue metadata, not users' watch history or personal preferences.
