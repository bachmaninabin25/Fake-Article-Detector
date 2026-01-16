# Fake Article Detector

A Python-based fake article detection system that analyzes news articles
stored in a MySQL database and determines their credibility using
keyword-based scoring.

## Features
- Store articles in MySQL
- Analyze articles using weighted fake keywords
- Generate fake score and credibility percentage
- Flag fake articles automatically
- Store results in CSV format

## Files
- `fake_news_detector.py` – Main program
- `keywords.txt` – Fake keywords with weights
- `results.csv` – Stores analysis results

## Requirements
- Python
- MySQL
- mysql-connector-python

## How to Run
1. Create a MySQL database named `fakenewsdb1`
2. Create an `articles` table
3. Update database password in code
4. Run:
```bash
python fake_news_detector.py
