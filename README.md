# Titanic Dataset - Mini Project (EDA)

This project uses the Titanic dataset to explore which factors affected passenger survival.

---
## 📂 Project Structure
D:\TY\MINI task
├── data
│ └── train.csv
├── images
│ ├── survival_by_sex.png
│ ├── survival_by_pclass.png
│ ├── age_kde_by_survival.png
│ ├── age_box_survival.png
│ ├── fare_by_pclass.png
│ ├── corr_matrix.png
│ └── survival_by_embarked.png
├── notebooks
│ └── titanic_analysis.ipynb
├── requirements.txt
└── README.md

## 📊 Dataset
- **Source**: Titanic dataset from Kaggle  
- **File used**: `train.csv` (inside the `data/` folder)  
- Columns include: Passenger class, Sex, Age, Fare, Embarked, and Survival.


---

## 📈 Visualizations

Here are some plots we created (stored in the `images/` folder):

### 1. Survival by Sex
![Survival by Sex](images/survival_by_sex.png)

### 2. Survival by Passenger Class
![Survival by Pclass](images/survival_by_pclass.png)

### 3. Age Distribution by Survival
![Age KDE](images/age_kde_by_survival.png)

### 4. Age Boxplot by Survival
![Age Box](images/age_box_survival.png)

### 5. Fare Distribution by Pclass
![Fare by Pclass](images/fare_by_pclass.png)

### 6. Correlation Matrix
![Correlation Matrix](images/corr_matrix.png)

### 7. Survival by Embarked Port
![Survival by Embarked](images/survival_by_embarked.png)

---

## 🔍 Key Observations
1. Females had a higher chance of survival than males.  
2. 1st class passengers had better survival rates than 3rd class.  
3. Children survived more often compared to older passengers.  
4. Higher ticket fares were linked to higher survival chances.  
5. People who embarked from **Cherbourg (C)** had the highest survival rate.

---

## ⚙️ How to Run
1. Clone this repository (or download ZIP).  
2. Open the folder in VS Code.  
3. Create a virtual environment and install dependencies:  
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
