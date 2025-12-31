# Political Sentiment & Engagement Analysis for Strategic Insights

This project analyzes public sentiment and engagement patterns in political discourse using Twitter data. The goal is to demonstrate how data-driven sentiment analysis can support political consulting, campaign strategy, and narrative monitoring.

---

## Problem Statement
Political consultancies rely on public opinion signals to understand voter sentiment, identify emerging narratives, and respond to rapidly changing political events. Social media platforms like Twitter provide real-time, large-scale data reflecting public reactions.

This project explores how sentiment analysis and engagement metrics can be used to extract meaningful insights from political conversations on social media.

---

## Data Source
The analysis is based on a public Twitter dataset containing political tweets along with metadata such as:
- Tweet text  
- Timestamp  
- Likes and retweets  

dataset link(kaggle): https://www.kaggle.com/datasets/adritpal08/dataset-of-indian-politics-tweets-and-reactions

---

## Approach

### 1. Data Cleaning & Preprocessing
- Removed URLs, mentions, and unnecessary noise from tweet text
- Converted timestamps to datetime format for time-series analysis
- Preserved raw tweet data while creating a cleaned text column for analysis

### 2. Sentiment Analysis
- Used **VADER (Valence Aware Dictionary and sEntiment Reasoner)** for sentiment scoring
- Generated sentiment polarity scores (positive, negative, neutral, compound)
- Classified tweets into **Positive**, **Negative**, and **Neutral** categories using standard thresholds

### 3. Exploratory Data Analysis
- Analyzed overall sentiment distribution
- Tracked sentiment trends over time to identify event-driven spikes
- Examined engagement (likes + retweets) across different sentiment categories

---

## Key Insights

- **Political discourse is highly event-driven:**  
  Sentiment trends show sharp spikes rather than smooth patterns, indicating that public opinion reacts strongly to real-world political events and announcements.

- **Negative sentiment drives higher engagement:**  
  Tweets with negative sentiment tend to receive higher engagement, suggesting that controversial or critical narratives spread more widely on social media.

- **Neutral content has limited reach:**  
  Emotionally charged content (positive or negative) dominates engagement, while neutral discourse generally attracts less attention.

- **Sentiment trends act as early signals:**  
  Sudden shifts in sentiment volume and polarity can serve as early indicators of emerging political narratives before they gain traction in traditional media.

---

## Why This Matters for Political Consulting
- Enables early detection of public mood shifts  
- Helps identify polarizing issues and dominant narratives  
- Supports data-backed campaign messaging and response strategies  
- Provides scalable, real-time insight into voter sentiment  

---

## Limitations
This analysis uses lexicon-based sentiment analysis, which may not fully capture sarcasm or nuanced political language. However, it offers fast, interpretable results suitable for exploratory analysis and strategic decision-making.

---

## Future Work
- Topic modeling to identify dominant political themes
- Supervised machine learning models for sentiment classification
- Real-time sentiment monitoring dashboards
- Geographic sentiment analysis (if location data is available)

---

## Conclusion
This project demonstrates how sentiment and engagement analysis of social media data can provide actionable insights for political consultancies, helping them understand public opinion dynamics and respond effectively to evolving political narratives.
