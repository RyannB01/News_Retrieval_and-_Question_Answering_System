# News Retrieval and Conversational AI System

Search a collection of news articles, choose one result and ask a question about it. BM25 ranks the articles by keyword relevance. A transformer then extracts an answer from the selected text, with named entity recognition as a fallback.

## Try retrieval in under a minute

From the repository root, run these commands in a Python 3.11 virtual environment. This example uses three short headlines and works without Oracle or model downloads.

```sh
python -m pip install rank-bm25==0.2.2
python -c "from preprocess import BM25Retriever; docs = ['Rover explores Mars', 'Markets open higher', 'Rain delays match']; print(BM25Retriever(docs).search('Mars', top_k=1))"
```

Expected output is `['Rover explores Mars']`. Try changing the query to `Rain` to see which headline ranks first.

## Run the full command-line application

1. Install the dependencies with `python -m pip install -r requirements.txt`.
2. Configure the Oracle connection in your local copy of `main.py`. Keep credentials out of commits. The application reads articles from `news_articles.content` as Oracle CLOBs and logs interactions to `queries(user_query, question, answer)`. The repository assumes these tables already exist.
3. Populate the article table before starting. The included `dataset_sample.csv` contains title and content columns. The separate `load_to_oracle.py` importer expects a tab-separated source with additional fields, so it needs adaptation for this sample.
4. Run `python main.py`. The first run downloads the QA and NER models from Hugging Face. Enter a search term, choose an article number and ask a question. Type `exit` to quit.

## Project structure

| File | Purpose |
| --- | --- |
| [preprocess.py](preprocess.py) | Lowercases and splits text, builds the BM25 index and ranks documents. |
| [mymodel.py](mymodel.py) | Loads deepset/roberta-base-squad2 for QA and dslim/bert-base-NER for entity recognition. |
| [main.py](main.py) | Runs the interactive terminal search and question loop. |
| [app.py](app.py) | Defines Flask routes for search results and article questions. |
| [load_to_oracle.py](load_to_oracle.py) | Imports article and category records into Oracle. |

## Web interface

The Flask entry point is `python app.py`. The browser interface also needs an Oracle connection and three files under `templates/` that are currently missing from this repository — `index.html`, `results.html` and `article.html`. Use the retrieval example above to try the ranking logic independently.

## Limitations

BM25 can miss articles that use different wording. The QA model can return an irrelevant passage when a question is vague or the selected article lacks the answer. Check the source article before relying on the result.

## Future improvements

- Compare keyword retrieval with embedding-based search.
- Complete the web interface and improve the reading experience.
- Add live news ingestion, authentication and personalized results.
