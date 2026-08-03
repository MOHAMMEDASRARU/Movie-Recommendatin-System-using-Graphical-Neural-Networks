# Movie-Recommendatin-System-using-Graphical-Neural-Networks
🎬 Movie Recommendation System using LightGCN
📖 Overview

The Movie Recommendation System is an AI-powered application that leverages Light Graph Convolutional Networks (LightGCN) to generate personalized movie recommendations based on user–movie interaction data. Built using the MovieLens 100K dataset, the system models users and movies as nodes in a graph, where user ratings represent the relationships between them.

By learning from these interaction patterns, the recommendation engine provides accurate and personalized movie suggestions through an interactive Streamlit web interface.

✨ Features
🎯 Personalized movie recommendations
🔍 Movie search functionality
📈 Trending movies section
⭐ GNN-based recommendation scores
🎛️ Filtering options for refined recommendations
📜 Recommendation history
💻 Interactive Streamlit-based user interface
🛠️ Technologies Used
Python
LightGCN (Graph Neural Network)
PyTorch
PyTorch Geometric
Streamlit
Pandas
NumPy
MovieLens 100K Dataset
🧠 How It Works

The recommendation system uses LightGCN, a Graph Neural Network specifically designed for collaborative filtering. It represents users and movies as nodes in a graph, with user ratings forming the edges between them.

Instead of relying on manually engineered features, LightGCN learns user preferences by aggregating information from neighboring nodes in the interaction graph. This enables the model to capture hidden relationships and deliver more accurate and personalized recommendations.

🏗️ System Workflow
Load and preprocess the MovieLens 100K dataset.
Construct a user–movie interaction graph.
Train the LightGCN model to learn user and movie embeddings.
Generate personalized movie recommendations.
Display recommendations, trending movies, search results, and recommendation scores through the Streamlit interface.
🎯 Objectives
Develop an intelligent movie recommendation system using Graph Neural Networks.
Improve recommendation accuracy through user–movie interaction modeling.
Provide a simple and interactive interface for exploring movie recommendations.
Demonstrate the practical application of Graph Neural Networks in recommendation systems.
🚀 Future Enhancements
Integration with TMDB API for movie posters and metadata.
Content-based and hybrid recommendation models.
User authentication and personalized watchlists.
Real-time recommendation updates.
Sentiment-aware recommendations using movie reviews.
Deployment on cloud platforms for public access.
<img width="1500" height="841" alt="image" src="https://github.com/user-attachments/assets/beea820d-460c-4cae-8e85-5da4318866cb" />
<img width="1503" height="833" alt="image" src="https://github.com/user-attachments/assets/e0d3f148-5fcb-4612-8267-ccb3e740f994" />
<img width="1500" height="981" alt="image" src="https://github.com/user-attachments/assets/54d62d77-432e-412e-aad7-744b9b341bab" />
<img width="1500" height="869" alt="image" src="https://github.com/user-attachments/assets/3dbde6dc-67c7-4b48-8f54-eebeb31d07f6" />
<img width="1500" height="810" alt="image" src="https://github.com/user-attachments/assets/289cd027-7105-429a-8989-e86b09ab4b9e" />
<img width="1500" height="745" alt="image" src="https://github.com/user-attachments/assets/1757d698-3e51-481b-921f-0f9cf9d6090e" />
