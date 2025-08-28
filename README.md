# 🍴 Zomato Data Analysis

## 📌 Project Overview
Understanding customer preferences and restaurant trends is crucial for making informed business decisions in the food industry.  
This project analyzes the **Zomato restaurant dataset** using Python to extract meaningful insights such as:  

- Do more restaurants provide online delivery compared to offline services?  
- Which types of restaurants are most favored by the general public?  
- What price range do couples prefer for dining out?  
- Which restaurants have the highest votes and ratings?  

---

## 📂 Dataset
- **Source**: Zomato restaurant dataset  
- **Format**: CSV file  
- **Key Columns**:
  - `name` → Restaurant name  
  - `online_order` → Online order availability (Yes/No)  
  - `rate` → Restaurant rating  
  - `votes` → Number of votes received  
  - `listed_in(type)` → Type of restaurant (Dining, Café, etc.)  
  - `approx_cost(for two people)` → Approximate cost for two people  

---

## 🛠️ Technologies Used
- **Python**  
- **Libraries**:
  - `pandas` → Data handling  
  - `numpy` → Numerical analysis  
  - `matplotlib` → Data visualization  
  - `seaborn` → Statistical plots  

---

## 🔎 Implementation Steps

### 1️⃣ Data Preprocessing
- Loaded dataset into Pandas DataFrame  
- Cleaned and processed `rate` column to float values  
- Checked for missing/null values  

### 2️⃣ Exploratory Data Analysis (EDA)
- **Restaurant Types**: Counted restaurants by category  
- **Votes by Type**: Compared total votes across restaurant types  
- **Most Voted Restaurant**: Identified restaurant with maximum votes  
- **Online vs Offline Orders**: Analyzed how many restaurants provide online orders  
- **Rating Distribution**: Histogram of restaurant ratings  
- **Couple Dining Costs**: Most common cost range for two people  
- **Ratings (Online vs Offline)**: Compared rating distributions using boxplot  
- **Heatmap Analysis**: Relation between restaurant type and online order availability  

---

## 📊 Key Insights
- Dining restaurants are the **most common type**  
- Restaurants with **online orders received better ratings** compared to offline ones  
- Couples **prefer restaurants with cost around ₹300** for two people  
- **Cafés prefer online orders**, while dining restaurants prefer offline  
- Majority of restaurants received ratings between **3.5 – 4.0**  

---

## 🚀 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/your-username/zomato-data-analysis.git
   cd zomato-data-analysis

2. Install required libraries

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Run the Jupyter Notebook

   ```bash
   jupyter notebook
   ```
4. Open the notebook and execute cells step by step

<img width="720" height="569" alt="image" src="https://github.com/user-attachments/assets/d3b06a79-5beb-4b71-a702-1ec418d52806" />
<img width="705" height="542" alt="image" src="https://github.com/user-attachments/assets/dec9d463-bcd1-45db-9219-13e7a413edfd" />
<img width="662" height="566" alt="image" src="https://github.com/user-attachments/assets/2c2f406e-beba-46a6-8049-ce3259767a5b" />


## 📌 Future Work

* Perform sentiment analysis on customer reviews
* Use ML models to predict restaurant ratings
* Compare data across different cities for regional insights

---

## 🙌 Acknowledgements

* Dataset inspired by **Zomato**
* Visualization ideas from **GeeksforGeeks** tutorials



