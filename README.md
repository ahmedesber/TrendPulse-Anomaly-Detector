# TrendPulse: price anomaly detector

TrendPulse scrapes product prices from the web, flags unusual ones with an Isolation Forest model, and shows the results in a React dashboard. I built it for an Advanced Python course at İstinye University.

![TrendPulse bar chart of 20 book prices, with the flagged outlier in red](docs/dashboard.png)

*The red bar is the item the model flagged.*

## How it works

```text
Books to Scrape -> BeautifulSoup -> pandas -> Isolation Forest -> JSON -> React + Plotly
```

1. **Scrape:** collects the title, price and star rating of 20 books from [Books to Scrape](http://books.toscrape.com), a site made for scraping practice.
2. **Clean:** turns prices like `£51.77` into numbers, and ratings like `Three` into a 1 to 5 scale.
3. **Detect:** runs scikit-learn's Isolation Forest on price and rating together, expecting about 5% outliers.
4. **Visualize:** draws every price as a bar, with outliers in red.

To test the model, the script changes the first book's price from £52.29 to £500. That is the one item the model flags.

## Run it

A processed data file is included, so the dashboard works straight away:

```bash
cd frontend
npm install
npm run dev
```

Then open `http://localhost:5173`.

To scrape fresh data and run the model again:

```bash
pip install -r requirements.txt
python analysis.py
mv processed_books.json frontend/src/
```

## Built with

Python, BeautifulSoup, pandas, scikit-learn, React, Vite and Plotly.

## Limitations and next steps

- The sample is one page of 20 books, with one planted outlier. More pages would be a better test.
- Each run is a single snapshot. Scraping on a schedule would let it catch price changes over time.

## Author

Ahmad Esber, Computer Engineering student at İstinye University · [LinkedIn](https://www.linkedin.com/in/ahmad-esber-b611a8265)
