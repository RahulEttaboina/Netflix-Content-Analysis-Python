# 🎬 Netflix Content Analysis using Python

> An Exploratory Data Analysis (EDA) project to uncover business insights from Netflix's global content library and provide strategic recommendations for content production and expansion.

---

# 📌 Project Overview

Netflix is one of the world's largest streaming platforms, offering thousands of movies and TV shows across multiple countries.

The objective of this project is to analyze Netflix's content catalog and identify patterns related to:

- Content distribution
- Movie vs TV Show trends
- Country-wise production
- Ratings
- Genres
- Directors
- Actors
- Content release trends

The insights generated from this analysis can help Netflix make data-driven decisions regarding future content production and international market expansion.

---

# 🎯 Business Problem

Netflix wants to answer the following questions:

- Which type of content (Movies or TV Shows) should Netflix invest in?
- Which countries produce the highest amount of content?
- How has content production changed over the years?
- Which genres are most popular?
- Which directors and actors appear most frequently?
- When is the best time to release new content?
- How can Netflix expand its business globally using data?

---

# 📂 Dataset Information

The dataset contains metadata for Netflix Movies and TV Shows.

### Features Included

| Column | Description |
|---------|-------------|
| show_id | Unique identifier |
| type | Movie or TV Show |
| title | Name of the content |
| director | Director name |
| cast | Actors |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating |
| duration | Movie duration / TV seasons |
| listed_in | Genre |
| description | Short description |

---

# 🛠️ Tech Stack

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 📊 Project Workflow

## 1. Data Collection

- Imported Netflix dataset
- Loaded data using Pandas

---

## 2. Data Cleaning

Performed:

- Missing value handling
- Duplicate checks
- Data type conversion
- Date formatting
- Duration cleaning
- Feature engineering

---

## 3. Data Preprocessing

Unnested multiple columns including:

- Director
- Cast
- Country
- Genre

This enabled deeper analysis of individual entities.

---

## 4. Exploratory Data Analysis

Performed:

### Univariate Analysis

- Movies vs TV Shows
- Ratings
- Release Years
- Duration Distribution
- Country Distribution

---

### Bivariate Analysis

- Country vs Content Type
- Genre vs Content Type
- Rating vs Content Type
- Release Trend by Year
- Monthly Content Addition

---

### Business Analysis

Analyzed:

- Top Countries
- Top Directors
- Top Actors
- Popular Genres
- Movie vs TV Show Trends
- Content Growth

---

# 📈 Key Business Insights

Some major findings include:

- Movies dominate Netflix's overall catalog.
- The United States contributes the largest amount of content.
- TV Shows have significantly increased in recent years.
- Drama, Comedy, and International Movies are among the most common genres.
- Content production has accelerated rapidly after 2015.
- Netflix has increasingly focused on global content expansion.

---

# 💡 Business Recommendations

Based on the analysis:

- Invest more in high-performing TV Show categories.
- Expand regional content production in emerging markets.
- Continue investing in International Movies.
- Increase collaborations with frequently successful directors.
- Focus on genres with consistently high audience demand.
- Plan strategic content releases based on historical trends.

---

# 📁 Repository Structure

```
Netflix_Data_Analysis/
│
├── Dataset/
│     └── netflix.csv
│
├── Notebook/
│     └── Netflix_Content_Analysis.ipynb
│
├── Report/
│     └── Netflix_Content_Analysis_Report.pdf
│
├── Images/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# 📸 Sample Visualizations

The notebook includes visualizations such as:

- Movie vs TV Show Distribution
- Content Growth by Year
- Top Producing Countries
- Most Popular Genres
- Ratings Distribution
- Monthly Content Addition
- Heatmaps
- Boxplots
- Countplots

---

# 🚀 How to Run

## Clone Repository

```bash
git clone https://github.com/<your-github-username>/Netflix_Data_Analysis.git
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Launch Notebook

Open:

```
Notebook/Netflix_Content_Analysis.ipynb
```

using

- Jupyter Notebook
- VS Code
- Google Colab

---

# 📚 Skills Demonstrated

This project showcases:

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Business Analytics
- Data Visualization
- Storytelling with Data
- Business Recommendation Generation

---

# 🎯 Learning Outcome

Through this project, I strengthened my understanding of:

- Real-world business problem solving
- Data preprocessing techniques
- Exploratory Data Analysis
- Python for Data Analytics
- Visualization best practices
- Converting data into actionable business insights

---

# 👨‍💻 Author

**Rahul Ettaboina**

Software Engineer | Aspiring Data Analyst

### Skills

- Python
- SQL
- Power BI
- Tableau
- Data Analytics

GitHub:
https://github.com/RahulEttaboina

---

# ⭐ If you found this project useful, consider giving it a Star!