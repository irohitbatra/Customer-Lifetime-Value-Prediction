## 📌 Overview  
The **Customer Lifetime Value (CLV) Prediction System** is a complete end-to-end machine learning project that predicts how much revenue a customer is likely to generate in the future.

This system includes:
- Python for preprocessing + model training  
- Machine learning regression models  
- Streamlit web app for live prediction  
- Clear visualizations (matplotlib / seaborn)  
- End-to-end automated pipeline  

---

## 🎯 Project Objectives  
- Analyze customer behavior patterns  
- Clean & preprocess raw datasets  
- Build & train a CLV prediction model  
- Create a **Streamlit UI** for real-time predictions  
- Visualize insights through charts  
- Provide business-level interpretations  

---

## 🧠 Key Features  
✅ Data Cleaning & Preprocessing  
✅ Exploratory Data Analysis (EDA)  
✅ Feature Engineering  
✅ Machine Learning Model Training (Regression)  
✅ Model Saving with Pickle  
✅ Streamlit-based Web Application  
✅ User-friendly input form for predictions  
✅ Charts & insight visualizations  

---

## 📂 Project Structure  

Customer Lifetime Value (CLV) Prediction System/
│
├── data/
│ └── customer_data.csv
│
├── models/
│ └── clv_model.pkl
│
├── src/
│ ├── preprocessing.py
│ ├── eda.py
│ ├── train_model.py
│ ├── predict.py
│ └── utils.py
│
├── app/
│ └── streamlit_app.py
│
├── screenshots/
│ ├── s1.png
│ ├── s2.png
│ ├── s3.png
│ ├── s4.png
│ └── s5.png
│
├── requirements.txt
└── README.md





## 🎨 Streamlit App Preview  



  
![Screenshot 1](ss/img1.png)

  
![Screenshot 2](ss/img2.png)

  
![Screenshot 3](ss/img3.png)

  
![Screenshot 4](ss/img4.png)


![Screenshot 5](ss/img5.png)

---

## ⚙️ Tech Stack  

| Component | Technology |
|----------|------------|
| Programming | Python |
| ML | Scikit-learn |
| Web App | Streamlit |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Model Saving | Pickle |
| Version Control | Git, GitHub |

---

## 🚀 Installation & Setup  

### ✅ 1. Clone the repository  
```bash
git clone https://github.com/your-username/clv-prediction.git
cd clv-prediction
✅ 2. Create a virtual environment
bash


python -m venv venv
venv\Scripts\activate  # Windows
✅ 3. Install dependencies


pip install -r requirements.txt
✅ 4. Run the Streamlit App
streamlit run app/streamlit_app.py
Your local app will open at:
http://localhost:8501

🧪 ML Model Overview
Metric	Value
MAE	fill your value
MSE	fill your value
RMSE	fill your value
R² Score	fill your value


📈 Insights Generated
Customers with higher purchase frequency tend to show higher CLV

Average order value strongly influences the predicted CLV

Feature selection and normalization significantly improved model accuracy

Streamlit app makes predictions accessible to non-technical users

📜 Future Improvements
Deploy on cloud (Render / Streamlit Cloud)

Add database integration

Add customer segmentation (RFM analysis)

Integrate AutoML for better models


👨‍💻 Author
Rohit Batra
IBM SkillBuild Intern
✨ Made with ❤️ by Rohit Batra