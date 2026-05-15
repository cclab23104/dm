```pip
!pip install requests beautifulsoup4 pandas nltk
```

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import nltk
from nltk.sentiment import SentimentIntensityAnalyzer
nltk.download('vader_lexicon')
sia = SentimentIntensityAnalyzer()
def get_reviews(url):
    response = requests.get(url)
    soup = BeautifulSoup(response.text, "html.parser")
    reviews = []
    for review in soup.find_all("p"):
        text = review.get_text().strip()
        if len(text) > 50:
            text = text[:120]
            reviews.append(text)
        if len(reviews) == 20:
            break
    return reviews
nike_url = "https://www.trustpilot.com/review/www.nike.com"
adidas_url = "https://www.trustpilot.com/review/www.adidas.com"
nike_reviews = get_reviews(nike_url)
adidas_reviews = get_reviews(adidas_url)
nike_df = pd.DataFrame(nike_reviews, columns=["Review"])
nike_df["Brand"] = "Nike"
adidas_df = pd.DataFrame(adidas_reviews, columns=["Review"])
adidas_df["Brand"] = "Adidas"
df = pd.concat([nike_df, adidas_df], ignore_index=True)
df["Score"] = df["Review"].apply(lambda x: sia.polarity_scores(x)["compound"])
def sentiment(score):
    if score > 0: 
        return "Positive"
    elif score < 0: 
        return "Negative"
    else: 
        return "Neutral"
df["Sentiment"] = df["Score"].apply(sentiment)
df["Score"] = df["Score"].round(3)
print("\nBrand Review Sentiment Analysis\n")
print(df.to_string(index=True))
print("\nSentiment Comparison Between Brands\n")
comparison = df.groupby(["Brand","Sentiment"]).size().unstack(fill_value=0)
print(comparison)
```
