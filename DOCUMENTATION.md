# Sentiment Analysis Application — System Documentation

## 1. Project Overview

This app is a Sentiment analysis tool designed to evaluate public opinion surrounding Manchester United football club. It aggregates textual data from online sources such as Reddit threads and football news articles and classifies sentiment as positive, negative, or neutral using the VADER sentiment analysis model.

The system provides a GUI that allows non-technical users to collect sentiment data, visualize results, compare results between fans and the geenral population and evaluate model performance using custom datasets.

The application is modular, configurable, and designed with future development in mind.


## 2. System Objectives

The goals of the system are:

- Provide a snapshot of current sentiment in Manchester united and general football communities
- Validate sentiment performance through testing tools
- Offer an accessible interface for non-technical users
- Maintain extensibility for adaptation to other clubs or datasets
- Display at least three orders of sentiment (Positive, Neutral and Negative)


## 3. System Architecture

The implemented system follows a modular structure consisting of:

### GUI Layer
- Built with Tkinter
- Provides user interaction and workflow control
- Utilises styles and matplotlib components to visualise results

### Data Collection Layer
- Retrieves Reddit discussions and news content using the Reddit JSON API
- Retrieves Football news articles using solely RSS feeds (Many potential sources do not offer RSS feeds)
- Filters content based on configurable keywords (currently only configurable in the code base and not in the app)

### Sentiment Processing Layer
- Uses VADER sentiment analysis
- Computes positive, negative, neutral, and compound scores
- Sentiment bands are configurable in the code base

### Evaluation Layer
- Accepts CSV datasets (currently only works if csv has at least 'text' and 'manual_sentiment' columns)
- Calculates performance metrics
- Generates confusion matrix

Flow of app

User Acesses GUI -> Clicks a Generate Sentiment Button -> Data Collection -> Sentiment Processing -> Results Display

User Acesses Evaluation GUI -> Uploads CSV and Clicks Button -> Sentiment Processing -> Results Display / Evaluations Metrics Display

## 4. Configuration Potential

- data_collection.py contains constant variables for Manchester United and General Reddit threads and RSS feed URL's
- CSV files dependant for sentiment analysis geenrated entirely from these sources
- Constant variables can be modified to add/remove sources as well as change the entire scope of the data to be analysed
- Constant variable MANCHESTER_UNITED_KEYWORDS filters news and threads based on the inclusion of Manchester United specific content
- This variable should be regularly updated to ensure the app functions as intended as players, staff come and go from the football club

## 5. Future Potential

- Alternative ML models (SVM/transformers) could provide a greater degree of sentiment understanding 
- Increase data sources to profit from the broader scope offered by other social medias
- Retrieve data from sources and assess the comments and subthreads that exist, as this offers data on whether people agree or disagree with the lead sentiment
- Implement a more efficient and aesthetic GUI such as a Web interface that doesnt require download or installation


## 6. Installation Guide
see also README.md

It is recommended to install the project dependencies inside a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # macOS / Linux
.\venv\Scripts\activate       # Windows
```

then to prepare the environment for the application

```pip install -r requirements.txt```