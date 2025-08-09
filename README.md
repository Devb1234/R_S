# Netflix Content Recommendation System

This project builds a simple recommendation system for Netflix content using Python, pandas, and TensorFlow. It processes a dataset (`netflix_content.csv`) and uses embeddings to recommend similar content based on title, language, and content type.

## Features
- Cleans and preprocesses Netflix content data
- Builds a neural network model for recommendations
- Provides functions to recommend similar content by title
- Example usage in Jupyter Notebook

## Requirements
- Python 3.7+
- pandas
- numpy
- tensorflow

Install dependencies with:
```bash
pip install -r requirements.txt
```

## Usage
1. Place your `netflix_content.csv` file in the project directory.
2. Run the Jupyter Notebook (`notebook.ipynb`) to train the model and get recommendations.

## Notebooks
- `notebook.ipynb`: Main notebook for data processing, model training, and recommendations.

## How to Recommend
Use the `recommend_similar` function in the notebook to get recommendations for a given title:
```python
recommend_similar('Stranger Things', top_k=5)
```

## License
This project is for educational purposes.
