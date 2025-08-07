🌍 Forecasting Climate Change Using Machine Learning
This project explores how machine learning models can be used to predict global temperature trends using environmental and demographic data from over 100 countries.

🔍 Problem Statement
Climate change is a critical global issue driven by factors like:

Industrial and agricultural CO₂ emissions

Deforestation and land use changes

Urban population growth

The goal is to forecast average annual temperatures and classify climate risk using supervised and unsupervised machine learning techniques.

📊 Data Sources
While the exact dataset is not publicly linked in this repo, the data includes:

CO₂ emissions (industrial, agricultural, transport)

Land use and forest area changes

Population statistics (urban/rural splits)

Agricultural production

These types of data are generally sourced from World Bank, FAOSTAT, and IPCC repositories.

⚙️ Project Workflow
Data Cleaning & Preprocessing

Missing values removed

Features standardized using StandardScaler

Temperature binned into Low/Medium/High for classification

Handling Class Imbalance

SMOTE (Synthetic Minority Oversampling)

Random Undersampling

Modeling Techniques

Regression Models:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Classification Models:

Decision Tree Classifier

K-Nearest Neighbors

Gaussian Naive Bayes

Random Forest

Multilayer Perceptron (MLP)

Unsupervised Learning:

K-Means Clustering

Hierarchical Clustering with Dendrogram

PCA for visualization

Model Evaluation

Regression: MAE, RMSE, R²

Classification: Accuracy, Precision, Recall, F1-score

Clustering: Elbow method and dendrogram inspection

🏆 Key Findings
Best Classifier: Decision Tree (with SMOTE), with accuracy

Best Regressor: Decision Tree Regressor on undersampled data

Key Contributors to Warming:

Fertilizer use

Industrial emissions

Forest area loss

Urban population growth

3 Cluster Groups Identified:

Industrialized nations

Agricultural economies

Forest-heavy or low-emission regions

📁 Files in This Repo
Yashwant_AgroFoodsProject.ipynb: The complete Jupyter Notebook with code and outputs

Project Report.docx: Full technical report including methodology, results, and citations

README.md: You're reading it.

🚀 Future Directions
Integrate time-series forecasting (e.g., LSTMs)

Incorporate satellite data and real-time environmental sensors

Explore regional model tuning using geographic metadata

Build a web dashboard for live temperature prediction

📚 References
Major references include:

Sevgin (2025) on ML-based temperature forecasting

Ajala et al. (2025) on CO₂ emission modeling

NASA and IPCC datasets for global environmental indicators

Chawla et al. (2002) for SMOTE method

(Full reference list is in Project Report.docx)

🙋 About the Author
Yashwant Singh Katailiha
Graduate Student | Data Scientist | Climate Tech Enthusiast
📧 Reach out via GitHub or email if you're interested in collaboration!
