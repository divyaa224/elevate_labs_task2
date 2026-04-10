# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

# 📌 AI & ML Internship – Task 2

This task conducts **exploratory data analysis** on the Titanic Dataset to analyze data patterns, relationships, and trends through visualization and statistics.

---

# 🎯 Objective

* Generate statistics
* Create histograms and box plots
* Pair plot and correlation matrix
* Analyze patterns and trends
* Draw inferences from features

---

# 🛠 Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

---

# 📂 Dataset

Titanic Dataset with passenger information including:

* Passenger ID
* Survived
* Class
* Name
* Gender
* Age
* Number of siblings/spouse aboard
* Number of parents/children aboard
* Ticket number
* Fare
* Cabin
* Port of embarkation

---

# 🔎 Step 0 – Loading Dataset & Importing Libraries

The dataset is loaded via Pandas and the required libraries were imported.

### Observations

* The dataset has passenger details
* The dataset has both numeric and categorical attributes
* The dataset has missing values in some columns

### Learnings

* Loading of datasets with Pandas
* Analysis of datasets
* Insights from data structure

---

# 📊 Step 1 – Summary Statistics Generation

The summary statistics and the information of the dataset were generated.

### Observations

* The age column has missing values
* The cabin column has missing values
* The embarked column has few missing values
* The majority of passengers belong to Pclass 3
* The fare attribute has a wide range

### Learnings

* Analysis of dataset structure
* Detection of missing values
* Categorization of attributes

---

# 🧹 Data Cleaning (Required Step)

Missing values were handled, and unnecessary columns were dropped.

### Observations

* The Cabin column had many missing values, hence deleted
* Missing values in the age column handled using median
* Missing values in the embarked column handled using mode
* The dataset became clean for analysis

### Learnings

* Techniques in data cleaning
* Dealing with missing values
* Data preparation for analysis
---

# 📈 Step 2 – Histograms and Boxplots

Numerical features were represented using histograms and boxplots.

### Discoveries

* Outliers present in the 'Fare' column
* Slight skewness observed in the 'Age' column
* Third-class passengers predominate in the dataset
* Some passengers paid very high fares

### What I Have Learned

* Detecting outliers in data
* The distribution of data values
* Visualization techniques in EDA

---

# 🔗 Step 3 – Pairplot and Correlation Matrix

The relationship between features was determined using pairplots and correlation matrices.

### Discoveries

* Positive correlation exists between 'Fare' and survival
* Negative correlation exists between passenger class and survival
* Passengers in higher classes survive more often
* 'Age' plays a small role in survival

### What I Have Learned

* Relationships among features
* Correlation analysis methods
* Important features identification

---

# 📊 Step 4 – Identify Patterns and Trends

Visualization was used to identify patterns in survival rates.

### Discoveries

* Females have better survival rates compared to males
* First-class passengers have better survival rates
* Third-class passengers have lower survival rates
* Younger passengers have higher survival rates

### What I Have Learned

* Pattern identification through visualization
* Categorical feature analysis的重要性
* Real-world data pattern understanding

#📌 Step 5 - Inference at the Feature Level

Feature engineering was done to create new features.

### Findings

* FamilySize feature created
* Passengers having small families have higher survival rate
* Passengers having large families have lower survival rate

### What I Learned

* Feature engineering
* Feature creation
* Feature-level insights

---

# 📈 Key Findings

✅ Women were more likely to survive compared to men
✅ First class passengers survived more
✅ Passengers who paid higher fares survived more
✅ Survival rate was high for children
✅ Passengers from small families have high survival rate
✅ Outliers present in fare
✅ Class affects survival rate highly

---

# 🧠 Conclusion

EDA helped in:

* Understanding the data
* Checking missing values in data
* Identifying outliers
* Pattern identification
* Feature creation

---

# 📁 Project Structure

Titanic-EDA
│
├── Titanic-Dataset.csv
├── task2_sachin_singh.ipynb
├── README.md

---

# 👨‍💻 Author

Divya Chaudhary
AI & ML Internship Task