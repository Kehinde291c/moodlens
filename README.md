# 🧠 MoodLens — AI Sentiment Intelligence

A clean, editorial-styled web app that uses Claude AI to perform deep sentiment analysis on any text, returning emotional tone breakdowns, key word detection, and confidence scoring.

## ✨ Features

- **Sentiment Classification** — Positive / Negative / Neutral with confidence %
- **Score Breakdown** — Individual scores for positive, negative, and neutral dimensions
- **Subjectivity Score** — How objective vs. subjective the text is
- **Emotional Tone Detection** — Identifies specific emotions (Joyful, Frustrated, Hopeful, etc.)
- **Key Word Highlights** — Extracts words driving the sentiment
- **Analysis History** — Tracks your last 5 analyses in-session

## 🚀 How to Run

Open `index.html` directly in any browser — no setup required.

```bash
open index.html
```

## 🛠 Tech Stack

| Tech | Purpose |
|------|---------|
| Vanilla HTML/CSS/JS | Frontend (zero dependencies) |
| Claude API (`claude-sonnet-4`) | NLP sentiment analysis |
| CSS animations | Score bars and transitions |

## 📸 How It Works

1. User inputs any text (review, tweet, article, email, etc.)
2. App sends text to Claude with a structured prompt requesting JSON
3. Claude performs multi-dimensional sentiment analysis
4. UI renders verdict banner, metric cards, tone bars, and keyword tags

## 💡 What I Learned

- Natural Language Processing (NLP) concepts: sentiment, subjectivity, tone
- Building real-time feedback UIs with vanilla JS
- Prompt design for extracting structured analytical data from LLMs
- Data visualization with pure CSS (animated bars, color-coded tags)

## 📁 Project Structure

```
moodlens/
└── index.html      # Complete app — single file
```

## 🔮 Future Improvements

- [ ] Batch analysis — paste multiple texts and compare
- [ ] CSV export of analysis results
- [ ] Sentiment trend chart over multiple inputs
- [ ] Language detection and multilingual support
- [ ] Twitter/URL input — paste a link and analyze the page
