# Sentiment Analysis Web App

A small web app that shows whether a piece of text is positive, negative or neutral.
It is built with Python and Streamlit, and compares two ready-made sentiment tools:
TextBlob for the whole text, and VADER for each word.

## What it does

- **Whole text (TextBlob):** shows polarity (negative to positive) and subjectivity
- **Word by word (VADER):** sorts words into positive, negative and neutral, with scores
- **Chart:** shows the TextBlob scores as a bar chart

## Run it

You need Python 3.

```bash
git clone https://github.com/rajeevsingh52003/Sentiment-Analysis.git
cd Sentiment-Analysis
pip install -r requirements.txt
streamlit run app.py
```

Then enter some text and click **Analyze**.

## How it decides

| Tool | Positive | Negative | Neutral |
|---|---|---|---|
| TextBlob (polarity) | above 0.1 | below -0.1 | anything between |
| VADER (compound score) | above 0.1 | -0.1 or below | anything between |

## Limits

- VADER scores each word separately here, so it misses phrases like "not good".
- Both tools use word lists and rules. This version does not train its own model.

## Built with

Streamlit, TextBlob, vaderSentiment, pandas and Altair.

## License

MIT
