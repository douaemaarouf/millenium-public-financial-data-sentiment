# Millennium Project — WICC Group 4

## 📌 Overview
This project was developed for **Millennium Project Day** with WICC (Women in Computing at Cornell).  
We investigated **trends in cryptocurrency**, focusing on how **public sentiment** influences the stock performance of Coinbase ($COIN).

Using a blend of **financial indicators**, **social sentiment** (Reddit, X/Twitter, news headlines), and **Google Trends**, we built forecasting models to test whether sentiment can act as a **leading indicator** for crypto markets.

## 🧑‍🤝‍🧑 Team
- **Kenza Daoudi** — CS & Econ ’27  
- **Douae Maarouf** — Info Sci & Comm ’27  
- **Varija Mehta** — CS ’27  
- **Krishna Patel** — CS ’26  
- **Sonja Wong** — CS ’28  

## 🗂️ Project Structure
- `Millenium.ipynb` — Main Jupyter Notebook with data work, sentiment analysis, and modeling.  
- `Millenium WICC Group 4 (1).pdf` — Final presentation slides (methods, results, and takeaways).  
  - 👉 **[View the presentation (PDF)](https://drive.google.com/file/d/1T4gi2rbCX8zeSQ_hehoBkWzel474au4Y/view?usp=sharing)**

## ⚙️ Methods & Tools
- **Data Sources:** Yahoo Finance (COIN price/volume/volatility), Google Trends, Reddit, X/Twitter, Google News API  
- **Preprocessing:** Cleaning, feature engineering, correlation analysis  
- **Sentiment Analysis:** Iterated from VADER → BERTopic → **RoBERTa** (final classifier)  
- **Models:** **Linear Regression**, **LSTM** (time-series), ARIMA (trial that underperformed)

## 📊 Key Findings
- **Search interest leads price:** Google Trends spikes for “Coinbase”/“cryptocurrency” often preceded major COIN price moves by **3–5 days**.  
- **Sentiment matters more in crypto:** Public sentiment was a **stronger predictor** for crypto equities than typical stocks.  
- **Simplicity wins on noisy data:** **Linear Regression** outperformed LSTM on our test window; LSTM smoothed noise better but tracked direction less tightly.  
- **Reddit > X for signal:** Reddit discussion yielded clearer sentiment signals than X/Twitter in our sample.

## 🚀 Future Directions
- Expand to **BTC, ETH, and DeFi** assets; compare cross-asset lead/lag structures.  
- Build **real-time pipelines** for live sentiment + trading integrations.  
- Explore **reinforcement learning** for adaptive entry/exit policies.  
- Enrich features (e.g., **on-chain metrics**, wallet flows) and refine sarcasm/finance lexicons for NLP.

## 🧪 Repro (optional)
> If you’d like to run the notebook:
1. Create env: `conda create -n millenium python=3.11 && conda activate millenium`  
2. Install deps: `pip install pandas numpy matplotlib seaborn duckdb beautifulsoup4 scikit-learn torch transformers bertopic yfinance google-api-python-client`  
3. Launch: `jupyter lab` → open `Millenium.ipynb` → run top-to-bottom.

## 🙏 Acknowledgments
Special thanks to our mentor **Elif Babaoğlu** for guidance and feedback throughout the project.
