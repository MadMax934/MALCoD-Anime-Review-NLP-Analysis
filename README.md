# MALCoD Anime Review NLP Project

## Contents
- `MALCoD_Anime_Reviews_10000_Complete.ipynb` — complete Google Colab notebook
- `data/MALCoD_Anime_Reviews_10000_Sample.csv` — cleaned 10,000-review sample

## Run in Google Colab
1. Open the notebook in Colab.
2. Upload `MALCoD_Anime_Reviews_10000_Sample.csv` when the loading cell asks for it.
3. Select Runtime → Run all.
4. Save/download the executed notebook after reviewing errors and outputs.

## Dataset preparation
The supplied raw `animeReviewsOrderByTime.csv` had a very wide padded layout: comment text was split across fields after punctuation/quotation marks. The preparation process reconstructed the comment field by joining non-empty fragments after the first 14 metadata fields. From the supplied source, 58,190 valid review records were parsed; 26 incomplete/invalid records were excluded. A reproducible 10,000-row rating-stratified sample was then created. Both original ratings and convenient analysis aliases are retained.

## Techniques
EDA; NLTK preprocessing; spaCy NER and POS; TF-IDF + Decision Tree; VADER; MALLET LDA; Tomotopy LDA; charts and exported tables.

## Caution
The data is historical and comments are sampled; findings are exploratory. Rating-based sentiment labels are proxies, not human-annotated ground truth. Do not report results for any model section that did not execute successfully.