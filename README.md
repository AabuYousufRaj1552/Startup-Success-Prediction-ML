# Startup Success Prediction

A comprehensive machine learning project that predicts startup success using multiple classification algorithms. This project analyzes various features of startups to determine their likelihood of success.

## 📊 Dataset

The dataset contains information about various startups and their characteristics. 

**Source:** [Startup Success Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/manishkc06/startup-success-prediction)

### Dataset Features
- Funding information (funding rounds, total funding amount)
- Company demographics (location, category, founding year)
- Operational metrics
- Target variable: Startup status (Operating/Closed)

## 🎯 Project Objective

Predict whether a startup will succeed or fail based on historical data using machine learning classification algorithms.

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries:**
  - pandas - Data manipulation and analysis
  - numpy - Numerical computing
  - matplotlib - Data visualization
  - seaborn - Statistical data visualization
  - scikit-learn - Machine learning algorithms and tools

## 🤖 Machine Learning Models

This project implements and compares four classification algorithms:

1. **K-Nearest Neighbors (KNN)** - Instance-based learning algorithm
2. **Random Forest** - Ensemble learning method using decision trees
3. **Naive Bayes** - Probabilistic classifier based on Bayes' theorem
4. **Logistic Regression** - Statistical model for binary classification

## 📈 Project Workflow

1. **Data Loading & Exploration**
   - Import dataset from Google Drive
   - Perform exploratory data analysis (EDA)
   - Check for missing values and data types

2. **Data Preprocessing**
   - Remove irrelevant columns
   - Handle missing values
   - Label encoding for categorical variables
   - Feature scaling using StandardScaler

3. **Model Training & Evaluation**
   - Split data into training (70%) and testing (30%) sets
   - Train multiple classification models
   - Evaluate using metrics: Accuracy, Precision, Recall
   - Generate confusion matrices and classification reports

4. **Comparison Analysis**
   - Visualize model performance comparisons
   - Analyze precision and recall trade-offs
   - Display confusion matrices for all models

## 📊 Visualizations

- Correlation heatmap of numeric features
- Class distribution bar chart
- Model accuracy comparison chart
- Precision and recall comparison chart
- Confusion matrices for all models

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.7+ installed on your system.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/startup-success-prediction.git
cd startup-success-prediction
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Run the Jupyter notebook:
```bash
jupyter notebook startup_success_prediction.ipynb
```

## 📝 Usage

1. Open the Jupyter notebook
2. Run all cells sequentially
3. The notebook will:
   - Load and preprocess the data
   - Train all four models
   - Display evaluation metrics
   - Generate comparison visualizations

## 📊 Results

The models achieve the following approximate performance:
- **Random Forest**: High accuracy with good balance between precision and recall
- **K-Nearest Neighbors**: Competitive performance with scaled features
- **Logistic Regression**: Good baseline performance
- **Naive Bayes**: Fast training with reasonable accuracy

*Note: Exact metrics may vary based on the specific dataset split.*

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Team

**CSE422 - Section 03 - Group 15**

## 🙏 Acknowledgments

- Dataset provided by [Kaggle](https://www.kaggle.com/datasets/manishkc06/startup-success-prediction)
- Scikit-learn documentation and community
- Course instructors and teaching assistants

## 📧 Contact

For any questions or suggestions, please open an issue in the repository.

---

**Note:** This project was developed as part of a artificial intelligence course assignment.