# Project2
Extract: your original data sources and how the data was formatted (CSV, JSON, pgAdmin4, etc.)
Transform: what data cleaning or transformation was required.
Load: the final database, tables/collections, and why this was chosen.

# End-to-End ETL Data Pipeline

## 📌 Project Overview
This project demonstrates a complete Extract, Transform, and Load (ETL) workflow. I led a 4-person data engineering team to process raw datasets from Kaggle, clean and restructure the data for analytical relevance, and load it into a centralized database. The finalized data was then presented through a custom-built web interface to improve accessibility and identify key trends.

## 🎯 Analytical Objective
To build a robust data pipeline capable of handling messy, real-world data and preparing it for advanced analysis, ultimately delivering a clean database and an accessible presentation layer for end-users.

## 🛠️ Tech Stack & Tools
* **Data Processing:** Python, Pandas (or relevant libraries used for transformation)
* **Database Management:** SQL / Relational Database (update with specific DB used, e.g., PostgreSQL, SQLite)
* **Presentation Layer:** HTML, CSS, Bootstrap
* **Collaboration:** GitHub, Git

## 📊 Methodology
1. **Extract:** Sourced raw, unstructured data from Kaggle.
2. **Transform:** Cleaned the data by handling missing values, filtering for relevance, standardizing formats, and joining necessary tables to create a cohesive dataset.
3. **Load:** Engineered the schema and loaded the transformed data into a relational database for secure storage and easy querying.
4. **Present:** Developed a responsive web page using HTML, CSS, and Bootstrap to display the findings and analysis reports derived from the clean database.

## 💡 Key Findings & Impact
* Successfully centralized disparate data sources into a single, query-optimized database.
* The customized frontend presentation improved data accessibility, enabling faster decision-making based on key identified trends.
* Demonstrated cross-functional leadership and project management by coordinating a 4-person technical team from conception to deployment.

## 🚀 How to Run the Project
1. Clone this repository: `git clone https://github.com/kkidw/Project2.git`
2. Run the data extraction and transformation scripts located in the `/scripts` folder.
3. Execute the database schema setup to load the finalized data.
4. Open `index.html` in a web browser to view the presentation layer.

## 📁 Repository Structure
* `/Resources`: Raw data files extracted from Kaggle.
* `/scripts`: Python or SQL scripts used for the ETL process.
* `/output`: The finalized database or exported clean files.
* `index.html` & `/css`: The frontend presentation files.
