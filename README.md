# 🚀 Open Source Contributor Recommendation System

An API-powered recommendation system that analyzes GitHub repositories and recommends high-quality open-source projects based on repository popularity, activity, and community engagement.

---

## 📌 Project Overview

Open-source contribution is one of the best ways for developers to gain experience and collaborate with the global developer community. However, finding suitable repositories can be challenging.

This project uses the GitHub API to collect repository data, analyze repository metrics, and rank repositories using a custom scoring system to identify the best projects for contributors.

---

## 🎯 Problem Statement

How can we identify and recommend high-quality open-source repositories for developers?

This project collects repository information from GitHub and ranks repositories based on:

- ⭐ Stars
- 🍴 Forks
- 🐛 Open Issues

The final ranking helps users discover popular and active repositories.

---

## 🛠️ Technologies Used

- Python
- GitHub API
- Requests
- Pandas
- NumPy
- Matplotlib
- Google Colab

---

## 📂 Dataset Features

The repository data was collected directly from the GitHub API.

| Feature | Description |
|----------|-------------|
| Repository | Repository Name |
| Stars | Number of Stars |
| Forks | Number of Forks |
| OpenIssues | Number of Open Issues |
| Language | Primary Programming Language |

---

## 🔄 Project Workflow

### 1. API Integration
- Connected to the GitHub API using a Personal Access Token.
- Retrieved repository information using search queries.

### 2. Data Collection
- Extracted repository metadata.
- Stored the collected data in a structured format.

### 3. Data Processing
- Created a Pandas DataFrame.
- Cleaned and organized repository information.

### 4. Repository Ranking
A custom scoring formula was created:

Score = (0.6 × Stars) + (0.3 × Forks) − (0.1 × Open Issues)

Repositories with higher scores were ranked higher.

### 5. Data Visualization
Generated visual insights including:

- Top repositories by score
- Language distribution
- Stars distribution

---

## 📊 Visualizations

### Top Recommended Repositories

![Top Repositories](images/top_repositories.png)

### Language Distribution

![Language Distribution](images/language_distribution.png)

### Stars Distribution

![Stars Distribution](images/stars_distribution.png)

---

## 📈 Results

- Successfully fetched repository data from the GitHub API.
- Built a custom repository ranking system.
- Identified highly active and popular repositories.
- Generated visual insights about repository trends.
- Demonstrated API integration and recommendation system fundamentals.

---

## 🔮 Future Improvements

- Add skill-based repository recommendations.
- Include contributor activity analysis.
- Analyze repository update frequency.
- Build an interactive Streamlit dashboard.
- Implement machine learning-based recommendation scoring.

---

## 👩‍💻 Author

**Shreya Kumari**

B.Tech CSE Undergraduate | Data Analytics & Machine Learning Enthusiast

---

## ⭐ If you found this project useful, consider giving it a star.