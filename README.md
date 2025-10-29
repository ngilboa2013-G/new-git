# 🚢 Titanic Dataset Analysis

## Project Description
This project analyzes the famous Titanic dataset, containing information about passengers aboard the ship that sank in 1912. The goal is to explore factors that influenced passenger survival.

## 📊 About the Dataset

The dataset contains information about 891 passengers and 12 variables:

- **PassengerId**: Unique identifier for each passenger
- **Survived**: Survival status (0 = No, 1 = Yes)
- **Pclass**: Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd)
- **Name**: Passenger name
- **Sex**: Gender
- **Age**: Age in years
- **SibSp**: Number of siblings/spouses aboard
- **Parch**: Number of parents/children aboard
- **Ticket**: Ticket number
- **Fare**: Passenger fare
- **Cabin**: Cabin number
- **Embarked**: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

## 🎯 Project Goals

1. Exploratory Data Analysis (EDA)
2. Identify factors affecting survival rates
3. Build predictive models for passenger survival
4. Visualize key insights

## 📁 Project Structure

```
titanic-analysis/
│
├── data/
│   ├── train.csv           # Training data
│   └── test.csv            # Test data
│
├── notebooks/
│   └── analysis.ipynb      # Initial analysis
│
├── src/
│   ├── data_cleaning.py    # Data cleaning
│   ├── feature_engineering.py
│   └── model.py            # Models
│
├── visualizations/         # Charts and visualizations
├── requirements.txt        # Dependencies
└── README.md
```

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.8+
pip install -r requirements.txt
```

### Installation
```bash
git clone https://github.com/YOUR_USERNAME/titanic-analysis.git
cd titanic-analysis
pip install -r requirements.txt
```

### Run Analysis
```python
python src/analysis.py
```

## 📦 Required Libraries

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## 📈 Key Results

- **Overall survival rate**: ~38%
- **Gender impact**: Females had significantly higher survival rates
- **Class impact**: First class passengers had the highest survival rate
- **Age impact**: Young children were prioritized for rescue

## 🔍 Interesting Insights

1. First class passengers had 2-3x higher survival chance than third class
2. "Women and children first" protocol was clearly followed
3. Family size showed a non-linear relationship with survival
4. Fare price strongly correlated with survival (likely due to class correlation)

## 📊 Visualizations

The project includes various visualizations:
- Survival rate by gender and class
- Age distribution of survivors vs non-survivors
- Correlation heatmaps
- Feature importance plots

## 🤖 Machine Learning Models

Models implemented:
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting

**Best Model Performance**: ~82% accuracy

## 🛠️ Feature Engineering

Created features:
- Family size (SibSp + Parch)
- Title extraction from names
- Age groups
- Fare bins
- Is alone (binary)

## 📝 Data Preprocessing

Steps taken:
1. Handling missing values (Age, Cabin, Embarked)
2. Encoding categorical variables
3. Feature scaling
4. Outlier detection and treatment

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Dataset source: [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic)
- Inspired by the Data Science community

## 📧 Contact

Your Name - [@your_twitter](https://twitter.com/your_twitter)

Project Link: [https://github.com/YOUR_USERNAME/titanic-analysis](https://github.com/YOUR_USERNAME/titanic-analysis)

---

⭐ Star this repository if you found it helpful!
