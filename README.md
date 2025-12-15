This project is an end-to-end machine learning based book recommendation system built using collaborative filtering techniques.
The goal of the system is to recommend books similar to a user’s interest based on user–item interaction patterns rather than explicit content features.

The project also includes an interactive Streamlit web application that allows users to:

Train the recommendation model

Select a book

Get top similar book recommendations

💡 Motivation

In real-world platforms, users are overwhelmed by choices. Recommendation systems help reduce this overload by intelligently suggesting relevant items.
This project was built to understand:

How collaborative filtering works internally

How similarity-based models behave on sparse data

How to structure an ML project like a production pipeline

🧠 Types of Recommendation Systems (Brief)
1️⃣ Content-Based Filtering

Uses item features (author, genre, description)

Recommends items similar to what the user liked before

Suffers from over-specialization

2️⃣ Collaborative Filtering (Used Here)

Uses user–item ratings

Finds similarity between users or items

Does not require item metadata

Commonly used in book/movie recommendation systems

3️⃣ Hybrid Systems

Combine content-based + collaborative methods

Used in large-scale production systems

🛠 About This Project

Recommendation approach: Item-based collaborative filtering

Similarity technique: Nearest Neighbors

Distance metric: Euclidean distance

Interface: Streamlit

Project structure follows a modular ML pipeline

⚙️ Machine Learning Workflow

Load and validate datasets

Clean and preprocess ratings and book metadata

Create a user–item interaction matrix

Train a Nearest Neighbors model

Store trained objects for inference

Serve recommendations via Streamlit UI

🧪 Dataset

The dataset used for this project is publicly available on Kaggle:

🔗 https://www.kaggle.com/ra4u12/bookrecommendation

It includes:

Book metadata

User ratings

User–book interactions
Tech Stack

Python

Pandas, NumPy

Scikit-learn

Streamlit

Machine Learning
Through this project, I learned:

How collaborative filtering works in practice

How to structure an ML project using pipelines

How to debug dependency and version issues

How to deploy ML logic using Streamlit

Best practices for cleaning and preparing a GitHub repository

Acknowledgement

This project is inspired by open-source recommender system implementations and has been refactored, customized, and extended as part of my learning in machine learning and applied recommendation systems.