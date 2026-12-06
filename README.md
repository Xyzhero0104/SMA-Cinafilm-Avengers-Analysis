# Social Media Analytics: The Avengers (2012) — Cinafilm Reviews

## Project overview
This project analyses audience reviews of *The Avengers* (2012) collected from Cinafilm. It demonstrates a Python-based social media/text analytics workflow, from web scraping and text preprocessing to sentiment analysis, named entity recognition, topic modelling, supervised classification and managerial interpretation.

## Data source
- Movie: https://www.cinafilm.com/movies/the-avengers-2012/
- User reviews: https://www.cinafilm.com/movies/the-avengers-2012/user-reviews/

The notebook collects review-page URLs and extracts review text, author, publication date and rating from individual review pages. Website structure, access rules and availability may change; scraping success is not guaranteed.

## Methods covered
1. BeautifulSoup-based web scraping
2. Data validation, cleaning and exploratory analysis
3. Tokenisation, stopword removal, POS tagging, lemmatisation and stemming
4. POS tagging and NLTK named entity recognition (NER)
5. Lexicon-based sentiment analysis using VADER
6. Custom rule-based sentiment scoring
7. LDA topic modelling
8. Character mention analysis using alias matching
9. TF-IDF + Linear SVM classification using rating-derived sentiment labels
10. Model evaluation, visualisations and export of analytical results

**Methodological note:** LDA is an unsupervised topic-modelling method. Linear SVM is a supervised text-classification method, not a second topic-modelling algorithm. The SVM target is derived from user ratings and should be interpreted as a proxy label rather than independent sentiment ground truth.

## Run the notebook
1. Open `SMA_Cinafilm_Avengers_Analysis.ipynb` in Google Colab.
2. Run cells from top to bottom.
3. The notebook creates `/content/SMA_Cinafilm_Project` and a `checkpoints` subfolder in the Colab runtime.
4. The scraping stage may take time and may be affected by website access restrictions.
5. Run the analysis cells after the review dataset has been collected and validated.

The notebook stores intermediate and final CSV/Excel files in the project folder. Colab runtime storage is temporary; download files you need to retain before disconnecting.

## Dependencies
See `requirements.txt`. The notebook also downloads required NLTK language resources during execution.

## Scope and limitations
The analysis is based on reviews of one film from one platform. Results should not be generalised to all film audiences, the wider entertainment industry, current preferences or box-office outcomes. Sentiment scores, NER labels, LDA topics and character-level proxies have known limitations; consult the notebook's analysis and interpretation before drawing conclusions.

## Repository contents
- `SMA_Cinafilm_Avengers_Analysis.ipynb` — complete source notebook (outputs cleared for readable code review)
- `requirements.txt` — Python package dependencies
