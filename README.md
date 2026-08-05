

# NeteaseSearchCommentAnalysis

A Python-based toolkit for crawling comments from **NetEase Cloud Music (网易云音乐)** and performing multidimensional data analysis. This project handles API authentication, comment scraping, text preprocessing, and visualization, including word clouds, like distributions, and sentiment analysis.

## 📦 Features
- **Secure API Access**: Implements NetEase's AES `params` and `encSecKey` encryption to successfully query songs, albums, and playlists.
- **Comment Crawler**: Paginates and extracts comment data (content, likes, user info, timestamps) and saves it to `test.csv`.
- **Text Processing**: Filters non-Chinese characters and normalizes whitespace using regex.
- **Keyword & Word Cloud**: Uses `jieba` for Chinese tokenization and generates frequency-based word clouds.
- **Statistical Visualization**: Plots like-count distributions and sentiment scores using `matplotlib`.
- **Sentiment Analysis**: Applies SnowNLP to score comment polarity and visualize positive/negative ratios.

## 🛠️ Installation

Requires Python 3.6+. Install the necessary third-party libraries:
```bash
pip install pandas requests jieba wordcloud matplotlib snownlp pycryptodome
```

> **⚠️ Font Requirement**: The analysis module uses `SimHei` and a custom `ziti.ttf` font for Chinese rendering. Ensure `ziti.ttf` is placed in the project root, or install a compatible Chinese font on your OS.

## 🚀 Usage

### 1. Crawl Comments
Run the crawler to search for content and export data:
```bash
python CommentCrawler.py
```
- Select search type: `1` (Song), `2` (Album), `3` (Playlist).
- Enter search keywords.
- Choose an index from the returned list to fetch comments.
- Results are automatically saved as `test.csv` in the current directory.

### 2. Analyze & Visualize
Run the analysis script to process the crawled data:
```bash
python CommentAnalysis.py
```
The script will:
1. Load `test.csv` and clean the text.
2. Perform word segmentation and keyword extraction.
3. Generate and save `wordcloud.jpg`.
4. Display pie charts for likes distribution and sentiment distribution.
5. Display a scatter plot of sentiment scores vs. likes.

## 📂 Project Structure
```
.
├── CommentAnalysis.py      # Text cleaning, word cloud, likes & sentiment visualization
├── CommentCrawler.py       # API pagination, JSON parsing, CSV export
├── SearchSongID.py         # AES encryption logic & NetEase search API client
└── test.csv                # Generated dataset (auto-created by crawler)
```

## 📝 Notes & Limitations
- **Encryption**: `SearchSongID.py` handles the complex AES-128-CBC + RSA signing required by NetEase's reverse-engineered API.
- **Weighted Sentiment**: The weighted sentiment feature is currently commented out in `CommentAnalysis.py` due to parameter instability awaiting expert calibration.
- **Rate Limiting**: The crawler uses basic pagination without explicit `time.sleep()` delays. If you encounter IP blocking, add delay logic to `get_comment()`.
- **Display**: Chinese plot titles and labels rely on `mpl.rcParams['font.sans-serif']`. On Linux/macOS, you may need to set `font.sans-serif` to a locally installed Chinese font to avoid `tofu` (square) characters.
