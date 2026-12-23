# search-engine

A small search engine written as a single Jupyter notebook: it crawls pages from a start URL, indexes their text, and ranks results with TF-IDF and two PageRank-style methods. A Tkinter window is the user interface.

University project from my informatics engineering studies, uploaded in January 2024. It is kept here as an archive and is not maintained.

## What the notebook does

- **Crawler** (`crawler` class): starts from the URL you enter, fetches pages with `requests`, extracts `<a href="...">` links with a regular expression, and follows `http` links until it has visited a few pages (depth 5 by default). Every link found is added to the document list.
- **Text processing** (`get_terms`): downloads a page, strips the HTML with BeautifulSoup, tokenises it with NLTK, removes English stop words and stems the words with the Porter stemmer.
- **Indexes**: an inverted index (term -> list of documents, built over the first 10 documents) and a boolean index (term present or not in each document).
- **TF-IDF search** ("tf idf" button): looks up each query word in the inverted index and prints the matching URLs with a TF-IDF score.
- **PageRank** ("page rank" button): an iterative PageRank implementation (damping factor 0.85, 20 iterations) that prints the rank of each node after every iteration.
- **Random-walk ranking** ("3rd method" button): builds a random directed graph with networkx over the matching documents, runs a 10,000-step random walk and lists the documents by how often they were visited.

## How to run it

1. Python 3 with Jupyter (the notebook was written on Python 3.8 with Anaconda).
2. Install the libraries it imports: `requests`, `beautifulsoup4`, `nltk`, `numpy`, `networkx` (Tkinter ships with most Python installs).
3. Download the NLTK data it uses once: `nltk.download('punkt')` and `nltk.download('stopwords')`.
4. Open `final 2try.ipynb` and run all cells. The last cell opens the window: enter a start URL, press "crawler", then enter a search word and choose one of the three ranking methods.

The crawler downloads real web pages, and every search downloads them again, so it is slow and needs an internet connection.

## Known limits

- The PageRank class is fed the boolean index of a word instead of the link graph between crawled pages, and the node count is fixed at 5, so its numbers are not a real PageRank of the crawl.
- The random-walk method uses a randomly generated graph, not the links the crawler found.
- The search buttons call `lb.delete(0, END)` after searching; `0` is not a valid index for a Tkinter `Text` widget, so this raises a `TclError` (visible in the saved output) and old results are not cleared.

## What I would do differently today

- Store the crawled pages and their links once, then build the index and a real link graph from that store instead of downloading pages again for every query.
- Keep the search logic in a Python module with tests and put the UI on top of it, instead of one notebook mixing both.
- Respect `robots.txt`, set timeouts and a crawl delay, and resolve relative links properly.
