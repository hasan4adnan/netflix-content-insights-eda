# 📺 Netflix Movies & TV Shows — Exploratory Data Analysis (EDA)


![BrandAssets_Logos_01-Wordmark](https://github.com/user-attachments/assets/96d5ed29-9707-42b3-aca2-c4109872135f)


This project presents a comprehensive exploratory data analysis (EDA) of Netflix's catalog of movies and TV shows.  

By examining the structure, distribution, and characteristics of the dataset, this analysis highlights key insights about Netflix's global content strategy, genre diversity, and yearly trends.

The notebook includes data cleaning, feature engineering, visualization, and analytical commentary — providing a complete overview of how Netflix's library has evolved over time.

---

## 🎯 Project Objectives

- Clean and preprocess the Netflix dataset  

- Explore distribution of Movies vs TV Shows  

- Analyze yearly trends: release year & year added  

- Identify top countries producing Netflix content  

- Investigate genre/category diversity  

- Examine movie duration distribution  

- Study TV show season counts  

- Extract visual patterns using Seaborn & Matplotlib  

---

## 📂 Dataset Overview

The dataset contains **8,800+ titles** and includes:

- **show_id** – Unique identifier  

- **type** – Movie or TV Show  

- **title** – Title of the content  

- **director** – Director(s)  

- **cast** – Main cast  

- **country** – Countries of production  

- **date_added** – When it was added to Netflix  

- **release_year** – Year of release  

- **rating** – Maturity rating  

- **duration** – Minutes (movies) or seasons (TV shows)  

- **listed_in** – Genre/categories  

- **description** – Short summary  

Additional engineered features:

- **duration_minutes** – Extracted numeric duration for movies  

- **seasons** – Extracted number of seasons for TV shows  

- **year_added & month_added** – From date_added  

---

## 🛠️ Tech Stack

This analysis uses Python's data science ecosystem:

- **Pandas** – Data cleaning & preprocessing  

- **NumPy** – Numerical operations  

- **Matplotlib** – Data visualization  

- **Seaborn** – Statistical visualizations  

- **Jupyter Notebook** – Analysis environment  

---

## 📊 Key Visualizations

### 1) Distribution of Movies vs TV Shows  

Shows whether Netflix catalog leans more toward films or series.

![Distribution of Movies vs TV Shows](visuals/Distribution%20of%20Movies%20vs%20TV%20Shows.png)

### 2) Trend of Content by Release Year  

Reveals how production has evolved across decades.

![Content Trend by Release Year](visuals/Content%20Trend%20by%20Release%20Year.png)

### 3) Trend of Titles Added to Netflix (Year Added)  

Highlights Netflix's expansion over time.

![Trend of Titles Added to Netflix](visuals/Trend%20of%20Titles%20Added%20to%20Netflix%20(Year%20Added).png)

### 4) Top Countries by Number of Titles  

Shows which countries contribute most content.

![Top Countries Producing Netflix Content](visuals/Top%20Countries%20Producing%20Netflix%20Content.png)

### 5) Genre Distribution  

Identifies the most common categories on Netflix.

![Genre Category Distribution](visuals/Genre%20:%20Category%20Distribution.png)

### 6) Movie Duration Distribution  

Analyzes runtime characteristics.

![Movie Duration Distribution](visuals/Movie%20Duration%20Distribution.png)

### 7) TV Show Season Distribution  

Reveals whether Netflix hosts mostly short or long-running series.

![TV Show Seasons Distribution](visuals/TV%20Show%20Seasons%20Distribution.png)

### 8) Correlation Heatmap  

Examines relationships among numerical features.

![Correlation Between Numeric Features](visuals/Correlation%20Between%20Numeric%20Features.png)

---

## 📥 How to Use the Notebook

1. Clone the repository  

```bash
git clone https://github.com/yourusername/netflix-eda.git
```

2. Open the Jupyter Notebook

```bash
jupyter notebook
```

3. Run the notebook cell by cell for a full walkthrough.

---

## 🧠 Insights Summary (Highlights)

- Movies dominate the Netflix catalog compared to TV shows.

- Content production has significantly increased in the 2000s and especially post-2010.

- The United States, India, and the United Kingdom are among the top-producing countries.

- Genres such as International TV Shows, Dramas, and Comedies appear most frequently.

- Most movies have runtimes between 80–120 minutes.

- TV shows commonly have 1–2 seasons, indicating a trend toward short-format storytelling.

---

## 📎 Project Structure

```
Netflix Content Insights Dashboard/
│
├── 📄 netflix-analysis.ipynb      # Main notebook with cleaning + EDA
├── 📄 README.md                   # Project documentation (this file)
├── 📁 data/
│   └── Netflix_Movies_and_TV_Shows.csv
├── 📁 src/                        # Source code directory (for future scripts)
└── 📁 visuals/                    # Generated visualization images
    ├── Distribution of Movies vs TV Shows.png
    ├── Content Trend by Release Year.png
    ├── Trend of Titles Added to Netflix (Year Added).png
    ├── Top Countries Producing Netflix Content.png
    ├── Genre : Category Distribution.png
    ├── Movie Duration Distribution.png
    ├── TV Show Seasons Distribution.png
    └── Correlation Between Numeric Features.png
```


---

## 🚀 Future Enhancements

- Build a recommendation system

- Perform clustering based on genres or embeddings

- Deploy dashboards using Streamlit

- Add sentiment analysis on descriptions

---

## 🙌 Author

Hasan Adnan

Software Engineer & Solution Architect 

Feel free to connect on LinkedIn!

---

## ⭐ Support

If you like this project, please star the repo ⭐

Contributions and suggestions are always welcome!

