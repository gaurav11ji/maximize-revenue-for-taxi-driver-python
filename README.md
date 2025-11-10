
# **Maximizing Revenue for Drivers Using NYC Yellow Taxi Trip Data (2020)**

### *One-line Summary:*

Data-driven analysis to understand how payment type, trip characteristics, and passenger behavior impact driver revenue.

---

## **1. Overview**

This project analyzes the NYC Yellow Taxi Trip Data (2020) to identify key factors affecting taxi driver revenue.
The main objective is to compare fare patterns across different payment methods and understand passenger behavior to suggest revenue-maximizing strategies.

---

## **2. Problem Statement**

Taxi drivers often struggle with inconsistent earnings, and payment behavior plays a major role in revenue patterns.
This project investigates **whether payment type affects fare amount** and how trip characteristics can help drivers maximize revenue.

---

## **3. Dataset**

**Dataset Used:** NYC Yellow Taxi Trip Records – 2020
**Columns Used:**

* passenger_count
* payment_type
* fare_amount
* trip_distance
* trip_duration (engineered feature)

**Note:** Full dataset is large. A cleaned/sample version is included.
Full dataset link can be added here once uploaded:
`https://www.kaggle.com/datasets/gauravpathak1789/yellow-tripdata-2020-01`

---

## **4. Tools & Technologies**

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Scipy (T-test)**
* **Scikit-learn (Regression Model)**
* **Jupyter Notebook**

---

## **5. Methods**

1. **Data Cleaning & Preprocessing**

   * Removed invalid values
   * Calculated trip duration
   * Standardized payment types

2. **Exploratory Data Analysis (EDA)**

   * Distribution of fares, distances, payment types
   * Passenger count patterns

3. **Hypothesis Testing (Two-Sample T-Test)**

   * Tested difference in fare between card vs cash

4. **Regression Analysis**

   * Modeled relationship between trip duration and fare amount

---

## **6. Key Insights**

* Card-paying customers travel **longer distances** and have **higher fares**.
* 67.5% of trips are paid using **card**, showing strong customer preference.
* Single-passenger rides dominate both payment categories.
* T-test confirms **significant difference** between cash and card fare averages.
* Duration strongly affects fare amount (positive relationship).

---

## **7. How to Run This Project**

### **1. Clone the repository**

```
git clone https://github.com/yourusername/nyc-taxi-revenue-analysis.git
cd nyc-taxi-revenue-analysis
```

### **2. Install dependencies**

```
pip install -r requirements.txt
```

### **3. Open Jupyter Notebook**

```
jupyter notebook
```

### **4. Run the notebook**

Open:

```
NYC_Taxi_Revenue_Analysis.ipynb
```

### **5. Dataset**

* Place the dataset in `data/` folder
* Or update the path inside the notebook

---

## **8. Results & Conclusion**

* Card payments generate **higher revenue** compared to cash.
* Customers paying by card tend to take **longer trips**.
* Hypothesis test confirms a **statistically significant** difference between average fares of card vs cash users.
* Drivers and taxi companies can maximize revenue by promoting card payments and ensuring seamless digital transactions.

---

## **9. Future Work**

* Build a **fare prediction model**
* Implement **trip demand forecasting**
* Create a **real-time insights dashboard (Power BI/Tableau)**
* Cluster customers by payment behavior
* API for live monitoring of taxi revenue metrics
* Scale the project to Big Data (12GB full dataset) using **Hadoop / Spark** for distributed processing.


---

## **10. Contact**

**Name:** Gaurav
**Email:** gaurav11ji@gmail.com

---

