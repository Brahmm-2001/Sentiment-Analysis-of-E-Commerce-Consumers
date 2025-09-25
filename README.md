# Sentiment Analysis of E-Commerce Consumers

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Build](https://img.shields.io/badge/Status-Completed-brightgreen)]()
[![GitHub Repo Size](https://img.shields.io/github/repo-size/Brahmm-2001/Sentiment-Analysis-of-E-Commerce-Consumers)](https://github.com/Brahmm-2001/Sentiment-Analysis-of-E-Commerce-Consumers)

## Project Overview
In the rapidly evolving landscape of e-commerce, understanding consumer sentiment is crucial for businesses to enhance customer satisfaction and optimize product offerings. This project focuses on analyzing e-commerce consumer reviews using **Machine Learning**, **Deep Learning**, and **Transformer-Based Models** to classify sentiments as positive, negative, or neutral.

The project also segments reviews based on length (short, medium, long) to evaluate how model performance varies with review complexity.

## Objectives
- Perform **Exploratory Data Analysis (EDA)** to uncover patterns and trends in e-commerce reviews.
- Compare the performance of various sentiment analysis models:
  - **Machine Learning:** Naive Bayes, Logistic Regression, SVM
  - **Deep Learning:** RNN, CNN
  - **Transformer-Based Models:** BERT
- Segment dataset into short, medium, and long reviews and evaluate model performance per segment.
- Provide actionable insights from consumer sentiment to guide business decisions.

## Tech Stack
- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Libraries & Frameworks:**  
    - Data Handling & Manipulation: `pandas`, `numpy`  
    - Text Preprocessing & NLP: `nltk`, `textblob`, `re`  
    - Machine Learning: `scikit-learn` (Naive Bayes, Logistic Regression, SVM)  
    - Deep Learning: `tensorflow`, `keras` (LSTM, Conv1D, Dense, Dropout)  
    - Transformer Models: `transformers` (BERT)  
    - Visualization: `matplotlib`, `seaborn`, `plotly`, `cufflinks`, `wordcloud`  
    - Miscellaneous: `random`, `string`, `warnings`  


## Dataset
- **Name:** Amazon Review Dataset  
- **Source:** [Kaggle](https://www.kaggle.com/datasets/mosesmoncy/amazon-review-dataset/data)  
- **Description:** A collection of Amazon reviews for the SanDisk Ultra MicroSDHC C10/UHS1 Memory Card (32/64 GB), containing reviewer details, ratings, review text, timestamps, helpfulness metrics, and calculated scores. This dataset provides a rich source for sentiment analysis and evaluating different ML, DL, and transformer-based models.


## Project Structure
```bash
Sentiment-Analysis-of-E-Commerce-Consumers/
│
├── Sentiment_Analysis_(Amazon_Consumers).ipynb.ipynb    # Your Jupyter notebook with EDA, model building, and evaluation
├── amazon.csv                  # Dataset file
├── README.md                   # Project documentation
└── requirements.txt            # Required Packages to Install
```

## Get Started

Follow these steps to run the project locally:

1. **Clone the repository:**
    ```bash
    git clone https://github.com/Brahmm-2001/Sentiment-Analysis-of-E-Commerce-Consumers.git
    cd Sentiment-Analysis-of-E-Commerce-Consumers
    ```

2. **Install required dependencies:**
    
    Make sure you have Python installed (preferably 3.8+). Then run:
    ```bash
    pip install -r requirements.txt
    ```

3. **Open the Jupyter Notebook:**
    ```bash
    jupyter notebook Sentiment_Analysis_(Amazon_Consumers).ipynb.ipynb
    ```

4. **Run the notebook to explore data preprocessing, model training, evaluation, and visualization of results.**

