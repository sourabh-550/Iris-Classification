# 🌸 Iris Flower Classification

This project is a machine learning application to classify Iris flowers into three species: *Iris setosa*, *Iris versicolor*, and *Iris virginica* based on features such as sepal length, sepal width, petal length, and petal width.

## 🛠️ Technologies & Libraries
- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Matplotlib & Seaborn (for EDA, optional)

## 📊 Dataset
The project uses the classic **Iris dataset** available from scikit-learn's datasets module. It contains 150 samples with 4 features each and 3 target classes.

## ⚙️ Project Steps

1. **Data Loading & Exploration**
   - Loaded dataset into a Pandas DataFrame
   - Checked structure and distribution of features and target

2. **Data Preprocessing**
   - Separated features and target
   - Split data into training and test sets (80:20 ratio)
   - Applied **StandardScaler** for feature scaling

3. **Model Training**
   - **K-Nearest Neighbors (KNN)** classifier
   - **Random Forest** classifier
   - Fitted models on training data

4. **Model Evaluation**
   - Evaluated models using **accuracy, confusion matrix, and classification report**
   - Compared performance of KNN and Random Forest

## 📈 Results
- KNN and Random Forest achieved high classification accuracy
- Random Forest generally provided better performance with robust predictions

## 💡 Conclusion
This project demonstrates how machine learning algorithms can effectively classify Iris flower species. It provides hands-on experience in:
- Data preprocessing
- Feature scaling
- Model training and evaluation
- Comparing multiple classifiers
