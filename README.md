#  Urban Air Health Monitor – AQI Prediction System

##  Project Overview
This project focuses on analyzing real-world air pollution data and predicting *Air Quality Index (AQI) categories* using machine learning.  
It also includes a *Flask-based web application* where users can input environmental parameters and get AQI predictions instantly.

The project covers the *complete ML lifecycle*:
- Data preprocessing & EDA
- Feature engineering
- Model training & evaluation
- Model persistence
- Web deployment using Flask

---

##  Objectives
- Analyze air pollution data to identify trends and patterns  
- Handle missing values and outliers effectively  
- Perform exploratory data analysis (EDA)  
- Convert AQI values into meaningful categories  
- Train and compare multiple ML models  
- Deploy the best-performing model using Flask  

---

##  Dataset Description
- *Source:* Government / Open-source dataset  
- *Format:* CSV  
- *Rows:* 10,000+  
- *Columns:* 11+  

### Key Columns
| Column Name | Description |
|------------|------------|
| pm2_5 | Fine particulate matter (≤ 2.5 µm) |
| pm10 | Particulate matter (≤ 10 µm) |
| no2 | Nitrogen dioxide concentration |
| so2 | Sulfur dioxide concentration |
| co | Carbon monoxide concentration |
| aqi | Air Quality Index value |
| date | Date of measurement |
| location | Monitoring location |

---

##  Data Preprocessing
- Missing value handling (mean, median, interpolation)  
- Outlier detection and treatment  
- Data type conversion  
- Feature scaling using StandardScaler  
- AQI value to category conversion  

---

##  Exploratory Data Analysis (EDA)
EDA was used to:
- Identify pollution trends and seasonal patterns  
- Analyze pollutant distributions  
- Detect correlations between pollutants  
- Compare AQI across locations  

*Visualizations used:*
- Line plots  
- Histograms  
- Bar charts  
- Correlation heatmaps  

---

##  Feature Engineering
- AQI categorization (Good, Moderate, Unhealthy, Hazardous)  
- Time-based features (day, month, year)  
- Aggregation of pollutant data  

---

##  Machine Learning Models Used
The following classification models were trained and evaluated:

- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree Classifier  
- Random Forest Classifier  
- K-Nearest Neighbors (KNN)  
- Naive Bayes Classifier  

### Model Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-score  

✔ *Random Forest Classifier achieved the best overall performance* and was selected for deployment.

---

##  Flask Web Application
The trained model is deployed using *Flask*.

### Features
- User-friendly web interface  
- Input parameters:
  - Temperature
  - Humidity
  - Pressure
  - Wind Speed
  - Wind Direction
- AQI category prediction
- AQI color legend for easy interpretation  

### Tech Stack
- Flask  
- HTML / CSS  
- Jinja2  
- Joblib  

---

##  Project Structure
Urban Air Health Monitor/ │ ├── Data/ │   └── air_quality_dataset.csv │ ├── Notebooks/ │   └── model_training.ipynb │ ├── Model/ │   ├── rf_model.save │   ├── scaler.save │   └── label_encoder.save │ ├── Flask-app/ │   ├── app.py │   ├── requirements.txt │   ├── templates/ │   │   ├── index.html │   │   └── prediction.html │   └── static/ │       └── images/ │           └── air_pollution.jpg │ ├── .gitignore └── README.md

##  How to Run the Flask App
cd Flask-app pip install -r requirements.txt python app.py
Open your browser and go to:http://127.0.0.1:5000/

## Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Flask  
- HTML / CSS  
- Jupyter Notebook  

---

##  Future Enhancements
- Integrate real-time AQI APIs  
- Deploy application on cloud platforms (Render / AWS / Railway)  
- Add interactive charts and dashboards  
- Location-based AQI prediction  

---

##  Author
*Abhijith vp*  
Computer Science with Data Analytics | Data Science  
Machine Learning | Flask 

