# 🌐 Russia-Ukraine War: Social Media & Discourse Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-VADER%20%7C%20LDA-green?style=for-the-badge)
![NetworkX](https://img.shields.io/badge/NetworkX-013243?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

> Analysing 90,000+ Reddit posts and YouTube comments on the Russia-Ukraine war using sentiment analysis (VADER), topic modelling (LDA), and network analysis (Louvain community detection + Independent Cascade Model) to surface cross-platform narrative differences and information spread patterns.

---

## 📌 Problem Statement

Social media platforms shape public discourse during geopolitical conflicts. This project investigates how narratives around the Russia-Ukraine war differ across Reddit and YouTube — examining sentiment polarisation, dominant topics, community formation, and how information propagates through social networks.

---

## 📂 Data Sources

| Platform | Collection Method | Volume |
|---|---|---|
| Reddit | PRAW (Reddit API) — `r/ukraine`, `r/russia`, `r/worldnews` | Posts + comments |
| YouTube | YouTube Data API v3 — war-related videos | Comments + replies |
| **Total** | | **90,000+ records** |

---

## 🗂️ Project Structure

```
russia-ukraine-nlp/
│
├── reddit_data_processing.ipynb      # Reddit EDA, VADER sentiment, LDA topic modelling
├── reddit_network_analysis.ipynb     # Reddit network graph, community detection, cascade model
├── youtube_data_processing.ipynb     # YouTube EDA, VADER sentiment, LDA topic modelling
├── youtube_network_analysis.ipynb    # YouTube network graph, community detection, cascade model
└── README.md
```

---

## 🔬 Methodology

### 1. Data Collection & Preprocessing
- Collected Reddit data via **PRAW** across conflict-related subreddits
- Collected YouTube comments and replies via **YouTube Data API v3**
- Text cleaning: lowercasing, stopword removal, punctuation stripping, tokenisation
- Merged title + body text for Reddit submissions; combined comments + replies for YouTube

### 2. Sentiment Analysis — VADER
- Applied **VADER (Valence Aware Dictionary and sEntiment Reasoner)** to all cleaned text
- Computed compound scores and classified into Positive / Neutral / Negative
- Visualised sentiment distributions, daily sentiment trends, and cross-platform comparisons
- Analysed correlation between sentiment and engagement metrics (score, upvote ratio, comment count)

### 3. Topic Modelling — LDA
- Vectorised text using **CountVectorizer** (max 1,000–4,000 features, min_df=5)
- Fitted **Latent Dirichlet Allocation (LDA)** with 6 topics per platform
- Visualised topic-word distributions using **pyLDAvis** (interactive) and word clouds
- Compared dominant topics across Reddit vs YouTube to identify narrative divergence

### 4. Network Analysis
- Built directed graphs from reply/comment thread structures using **NetworkX**
- Computed graph statistics: degree distribution, clustering coefficient, connected components
- Applied **Louvain community detection** on full graph and top-50 nodes
- Modelled information spread using the **Independent Cascade Model**
- Analysed 1-degree and 2-degree neighbours of highest-engagement nodes

---

## 📊 Key Findings

- **Sentiment divergence:** Reddit and YouTube showed distinct sentiment polarisation patterns, with platform-specific narrative framing
- **Topic differences:** Reddit discussions skewed toward geopolitical/military analysis; YouTube comments reflected more emotional and humanitarian themes
- **Network structure:** Identified distinct community clusters via Louvain detection, with a small number of high-degree nodes driving disproportionate information spread
- **Cascade model:** Simulated information propagation revealed rapid early spread concentrated within tight communities before cross-community diffusion

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Data Collection | PRAW, YouTube Data API v3 |
| NLP | VADER (NLTK), LDA (Scikit-learn), CountVectorizer |
| Visualisation | pyLDAvis, WordCloud, Seaborn, Matplotlib |
| Network Analysis | NetworkX, Louvain (community), Independent Cascade Model |
| Data Processing | Pandas, NumPy, NLTK |

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/tanishq19/russia-ukraine-nlp.git
cd russia-ukraine-nlp

# 2. Install dependencies
pip install pandas numpy nltk scikit-learn networkx matplotlib seaborn pyLDAvis wordcloud praw google-api-python-client python-louvain jupyter

# 3. Download NLTK resources
python -c "import nltk; nltk.download('vader_lexicon'); nltk.download('stopwords')"

# 4. Add your API credentials
# - Reddit: create a PRAW config with client_id, client_secret, user_agent
# - YouTube: obtain a YouTube Data API v3 key from Google Cloud Console

# 5. Run notebooks in order:
#    reddit_data_processing.ipynb  →  reddit_network_analysis.ipynb
#    youtube_data_processing.ipynb →  youtube_network_analysis.ipynb
jupyter notebook
```

> **Note:** Raw data files are not included. API credentials are required to collect fresh data.
