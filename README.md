# Retail Sales Analysis and Forecast using Machine Learning

**Introduction**

Forecasted monthly retail sales using regression-based models; visualized performance trends, anomalies, and category-wise breakdown in Power BI. This project employs advanced machine learning techniques with a focus on thorough data preprocessing, feature engineering, and rigorous model evaluation. A streamlined Streamlit application integrates Exploratory Data Analysis (EDA) to uncover trends and generate personalized forecasts. The dashboard empowers users to explore top-performing stores and departments, analyze feature impacts, and make data-driven decisions within the dynamic retail environment.

<br />

**Table of Contents**

1. Key Technologies and Skills
2. Installation
3. Usage
4. Features
5. Contributing
6. License
7. Contact

<br />

**Key Technologies and Skills**
- Python
- Scikit-Learn
- PostgreSQL
- Numpy
- Pandas
- Plotly
- Matplotlib
- Seaborn
- Streamlit

<br />

**Installation**

To run this project, you need to install the following packages:

```python
pip install scikit-learn
pip install xgboost
pip install psycopg2
pip install numpy
pip install pandas
pip install plotly
pip install matplotlib
pip install seaborn
pip install streamlit
```

<br />

**Usage**

To use this project, follow these steps:

1. Clone the repository: ```git clone https://github.com/gopiashokan/Retail-Sales-Forecast.git```
2. Install the required packages: ```pip install -r requirements.txt```
3. Run the Streamlit app: ```streamlit run app.py```
4. Access the app in your browser at ```http://localhost:8501```

<br />

**Features**

**Data Preprocessing:**

- **Data Understanding**: The dataset includes store, sales, and feature data with attributes like store ID, department, date, type, size, weekly sales, holidays, temperature, fuel price, markdowns, CPI, and unemployment. The goal is to predict weekly sales, used as the target variable.

- **Encoding and Type Conversion**: Categorical features are converted to numerical form, ensuring compatibility with machine learning models. Data types are standardized for efficient processing.

- **Handling Null Values**: MarkDown columns contain over 50% missing values. We apply machine learning-based imputation techniques to fill these values, improving data quality for downstream modeling.

- **Feature Engineering**: Additional features are created to enhance predictive performance. Correlation analysis indicates that features like Size and Type show some correlation with sales, prompting further enhancement efforts.

**Machine Learning Regression Model**:

- **Multiple Models**: Two models are trained — one with MarkDown features and one without — to assess their impact on performance.

- **Algorithm Assessment**: Several regression algorithms are evaluated using R-squared metrics. Data is split into training and testing sets to evaluate accuracy and overfitting.

- **Algorithm Selection**: Extra Trees Regressor and Random Forest Regressor perform well. Random Forest is selected due to its high accuracy and balanced interpretability.

- **Model Accuracy**: Final models achieve 97.4% and 97.7% accuracy. Model evaluation includes MAE, MSE, RMSE, and R-squared metrics.

- **Model Persistence**: The trained model is saved as a pickle file for future predictions.

**Exploratory Data Analysis (EDA) - Streamlit Application:**

**SQL Integration**: 
- After sales predictions, data is migrated to PostgreSQL for storage and querying. SQL is used for efficient retrieval and analysis.

**Top Sales**: 
- Identify top 10 stores and departments based on weekly sales, filterable by date and scope (overall/store-specific).

**Comparison**: 
- Analyze key features like store type, size, temperature, CPI, fuel price, and unemployment in relation to sales trends.

**Features**: 
- Understand how different feature ranges influence weekly sales through interactive visualizations.

**Prediction**: 
- Input fields for date, store, department, holiday, and environmental factors are used to generate sales forecasts using the trained model.

<br />

**Contributing**

Contributions to this project are welcome! If you encounter any issues or have suggestions for improvements, please feel free to submit a pull request.

<br />

**License**

This project is licensed under the MIT License. Please review the LICENSE file for more details.

<br />

**Contact**

📧 Email: akhileshvajrala@gmail.com

🌐 LinkedIn: [linkedin.com/in/vajrala-akhilesh-0b4610249](https://www.linkedin.com/in/vajrala-akhilesh-0b4610249)

For any further questions or inquiries, feel free to reach out. We are happy to assist you with any queries.
