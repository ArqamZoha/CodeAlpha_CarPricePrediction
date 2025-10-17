**Used Car Price Prediction**

**Project Overview**

This project focuses on solving a real-world regression problem: predicting the selling price of used cars. By analyzing various features of a car, such as its present price, age, and kilometers driven, we build a machine learning model that can provide an accurate price estimate.

The complete data analysis, feature engineering, and model development are detailed in the CarPricePrediction.ipynb Jupyter Notebook.

You can upload your feature_importance.png to a site like Imgur and paste the link here to display it.

**Dataset**

The dataset contains information about used cars listed for sale. The key features include:

Present_Price: The current showroom price of the car (in Lakhs).

Driven_kms: The total kilometers the car has been driven.

Fuel_Type: The type of fuel the car uses (Petrol, Diesel, CNG).

Selling_type: The type of seller (Dealer, Individual).

Transmission: The car's transmission type (Manual, Automatic).

Year: The year the car was manufactured.

The target variable is the Selling_Price of the car (in Lakhs).

**Project Workflow**

Data Loading & Inspection: The dataset is loaded and checked for missing values and inconsistencies.

Exploratory Data Analysis (EDA): Comprehensive visualizations (histograms, boxplots, correlation heatmap) were used to uncover trends, patterns, and relationships between features.

Feature Engineering: A new feature, Car_Age, was created from the Year column to better represent the car's age.

Data Preprocessing: Categorical features like Fuel_Type were converted into a numerical format using one-hot encoding.

Model Training: A Random Forest Regressor was chosen for its high performance and ability to capture complex relationships in the data.

Model Evaluation: The model was evaluated on a test set using the R-squared metric.

**Results**

The model performed exceptionally well in predicting the selling price of used cars.

R-squared Score: The model achieved an R-squared value of 0.97 on the test data, indicating that it can explain 97% of the variance in car prices.

Feature Importance: The analysis revealed that Present_Price and Car_Age are the most significant factors in determining a car's resale value.

**Technologies Used**

Python: The core programming language for the project.

Pandas: For data manipulation and analysis.

Scikit-learn: For model training, preprocessing, and evaluation.

Matplotlib & Seaborn: For data visualization.

Jupyter Notebook: For interactive development and documentation.

**How to Run**

Clone this repository to your local machine.

Ensure you have Python and the required libraries installed. You can install them using pip:

  pip install pandas scikit-learn matplotlib seaborn jupyter

Open the CarPricePrediction.ipynb file in Jupyter Notebook.

Run the cells sequentially to see the analysis and results.
