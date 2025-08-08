
![Logo](https://www.iabac.org/blog/uploads/images/202312/image_870x_6585169cd4e6d.jpg)

# 🧠 Predicting Housing Prices in Ames, Iowa

**Machine Learning Regression Pipeline by Sahil Verma**  
*Built using A.I-enhanced Machine Learning techniques for modeling, analysis, and visualization.*

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-darkgreen?logo=plotly)
![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-blue?logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/Model-XGBoost-red?logo=xgboost)
![AI Powered](https://img.shields.io/badge/Built%20With-A.I%20&%20ML-critical?logo=openai)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

---

## 📘 Project Overview

This project demonstrates a full end-to-end **Machine Learning pipeline** to predict housing prices in **Ames, Iowa** using structured data with 79 features. It includes everything from data cleaning and exploration to advanced modeling and interactive visualizations — following real-world, production-ready standards.

> *Predicting housing prices is of interest to potential buyers, sellers, and organizations alike. Multiple online platforms offer, for example, a free “price estimate” based on underlying machine learning models. For this assignment, we are going to build the best machine learning model we can for Ames, Iowa.*

---

## 🙋 Author

- **Name**: Sahil Verma  
- **Role**: Data Science & Machine Learning Enthusiast  
- **Focus**: Building professional-grade, explainable AI/ML models with actionable insights

---

## 🎯 Project Goals

- Explore and preprocess real estate data with 79 numerical & categorical features
- Build and evaluate **multiple ML models** (Linear, Decision Tree, k-NN, LASSO, Random Forest, XGBoost)
- Apply **AI/ML concepts** like log-transformation, L1 regularization, and segmentation
- Visualize predictions interactively and compare model performance
- Provide clear business insights from modeling outputs

---

## ⚙️ Tools & Technologies Used

| Category             | Tools / Libraries                            |
|----------------------|-----------------------------------------------|
| Language             | Python                                        |
| Data Analysis        | Pandas, NumPy                                 |
| Visualization        | Plotly, Matplotlib                            |
| Machine Learning     | Scikit-learn, XGBoost                         |
| Documentation        | Jupyter Notebook, Markdown, Word (.docx)     |

---

## 🔍 AI & Machine Learning Techniques Applied

| Technique                     | Purpose                                                                 |
|------------------------------|-------------------------------------------------------------------------|
| Log Transformation           | Normalize skewed target variable (SalePrice) for better model fitting  |
| LASSO Regularization         | Feature selection & reducing model complexity                          |
| k-NN, Decision Tree           | Baseline models to understand data non-linearity                       |
| Random Forest & XGBoost      | High-performance ensemble models for accuracy                          |
| Segmented Modeling           | Built individual models for top 3 `House Style` categories             |
| Interactive Visualizations   | Used Plotly for better interpretability of actual vs predicted values  |

---

## 📈 Results Summary

| Model                         | RMSE (Root Mean Squared Error) |
|------------------------------|-------------------------------|
| Linear Regression             | 121262720738908.95           |
| Decision Tree                 | 45754.62                     |
| k-Nearest Neighbors (k-NN)    | 34828.32                     |
| LASSO (Log-Transformed)       | 52087.19                     |
| Segmented LASSO (Best Style)  | 28048.55                     |
| Random Forest                 | 32008.69                     |
| XGBoost                       | 30496.24                     |

---

## ✅ Key Challenges & Solutions

| Challenge                                        | Solution Implemented                                                |
|--------------------------------------------------|----------------------------------------------------------------------|
| Skewed target distribution                       | Applied `np.log1p` and evaluated results after inverse transform     |
| High-dimensional categorical data                | Used one-hot encoding + LASSO to simplify                          |
| Overfitting in simple tree models                | Switched to ensemble methods with regularization (RandomForest/XGB) |
| Interpretability vs Accuracy trade-off           | Balanced using LASSO and model comparison chart                     |
| Business segmentation requirement                | Trained custom models for top 3 `House Style` segments              |

---

## 📊 Visualizations

- ✅ Heatmap of correlations
- ✅ Price vs Features interactive plots
- ✅ Actual vs Predicted plots (for each model)
- ✅ Final RMSE comparison bar chart

## 📸 Screenshots are added here for better preview :

> <img width="1428" height="767" alt="Screenshot 2025-08-08 132918" src="https://github.com/user-attachments/assets/8030a54e-31ae-4c6f-8542-8e39b286f8ff" />
> <img width="1425" height="774" alt="Screenshot 2025-08-08 131604" src="https://github.com/user-attachments/assets/11945643-7847-4fa6-8591-911b01bf0d0d" />
> <img width="1424" height="773" alt="Screenshot 2025-08-08 131641" src="https://github.com/user-attachments/assets/f4fe4e1f-ab45-4d0f-b8ff-0d8751db97d4" />
> <img width="1424" height="717" alt="Screenshot 2025-08-08 131754" src="https://github.com/user-attachments/assets/84df2326-c9a7-47b5-9282-9897b7688979" />
> <img width="1422" height="660" alt="Screenshot 2025-08-08 131951" src="https://github.com/user-attachments/assets/9c10afe8-54b2-490d-b599-ee273a203c1e" />
> <img width="1426" height="709" alt="Screenshot 2025-08-08 132127" src="https://github.com/user-attachments/assets/92bc550a-6c24-41af-8ceb-8cad2de9c6f0" />
> <img width="1423" height="692" alt="Screenshot 2025-08-08 132149" src="https://github.com/user-attachments/assets/8d609c19-e12b-4178-a794-d74f777f204f" />
> <img width="1081" height="499" alt="Screenshot 2025-08-08 132222" src="https://github.com/user-attachments/assets/156910cf-a1d8-4810-8a4e-3ea337fd6f3c" />
> <img width="1423" height="706" alt="Screenshot 2025-08-08 132305" src="https://github.com/user-attachments/assets/3b1a93fe-3a58-4203-909c-90c23f479127" />
> <img width="1423" height="696" alt="Screenshot 2025-08-08 132332" src="https://github.com/user-attachments/assets/3da8bbd8-dd43-405f-a9e4-ba564310ab2c" />

---

## ▶️ How to Run This Project

1. Clone the repository  
2. Install dependencies using `pip install -r requirements.txt`  
3. Run the main notebook: `Housing_Price_Prediction_Sahil_Verma.ipynb`  
4. Optional: Export results using the built-in `.docx` generation block

---

## 📌 Final Notes

This project is a complete ML pipeline built for real-world decision-making.  
From data cleaning and preprocessing to model comparison and business insight — it’s designed for clarity, performance, and presentation.

**Built with Machine Learning ❤️ and A.I by Sahil Verma**
