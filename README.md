# **Mall Customers Analysis**

## **Project Overview**
This project is an exploratory data analysis (EDA) on a dataset containing information about mall customers. The dataset includes details like customer age, gender, annual income, and spending score. The goal of this project is to gain insights into customer behavior, identify patterns, and perform basic visual analysis of the data to understand the key factors influencing spending and shopping habits.

### **Main Objectives of the Project:**
- **Customer Segmentation**: To group customers based on their age, income, and spending score using KMeans clustering.
- **Exploratory Data Analysis (EDA)**: To analyze and visualize the relationship between different features like income, spending score, and age.
- **Data Cleaning**: Handling missing values, correcting data types, and cleaning the dataset for further analysis.
- **Visualization**: Using visualizations to identify trends and patterns within the dataset to help in data-driven decision making.

## **Technologies Used**
- **Python**: Programming language for data analysis.
- **Pandas**: Data manipulation and analysis library.
- **Matplotlib**: Library for creating static, animated, and interactive visualizations.
- **Seaborn**: Statistical data visualization library based on Matplotlib.
- **Scikit-learn**: Machine learning library for clustering analysis (KMeans).

## **Data Overview**
The dataset `Mall_Customers.csv` contains the following columns:

- **CustomerID**: Unique identifier for each customer.
- **Gender**: Gender of the customer (Male/Female).
- **Age**: Age of the customer.
- **Annual Income (k$)**: The annual income of the customer in thousands of dollars.
- **Spending Score (1-100)**: A score assigned to customers based on their spending behavior.

### Sample data:
| CustomerID | Gender | Age | Annual Income (k$) | Spending Score (1-100) |
| --- | --- | --- | --- | --- |
| 1 | Male | 19 | 15 | 39 |
| 2 | Male | 21 | 15 | 81 |
| 3 | Female | 20 | 16 | 6 |
| 4 | Female | 23 | 16 | 77 |

## **Installation Instructions**

To run this project, you will need to install the required libraries. You can use **pip** or **conda** to install the dependencies.

### **Install via pip**:
bash
pip install pandas matplotlib seaborn scikit-learn

### **Install via conda**:
bash
conda install pandas matplotlib seaborn scikit-learn

Once the libraries are installed, you can load the project and start analyzing the dataset using the provided Python scripts and Jupyter Notebook.

## **Steps for Running the Project**

1. **Clone the repository** (if applicable):
   Clone the repository containing the project files to your local machine:
   ```bash
   git clone https://github.com/yourusername/mall-customers-analysis.git
   ```

2. **Navigate to the project directory**:
   ```bash
   cd mall-customers-analysis
   ```

3. **Open the Jupyter Notebook**:
   Launch Jupyter Notebook by running the following command in the terminal:
   ```bash
   jupyter notebook
   ```
   Open the `Mall_Customers_Analysis.ipynb` file in Jupyter Notebook.

4. **Run the Python script**:
   Alternatively, you can run the script `mall_customers_analysis.py` directly if you prefer running it in a Python environment.

## **Data Preprocessing**

### **1. Data Cleaning**:
- Missing values are handled using the `dropna()` method.
- Incorrect or irrelevant data is filtered and removed to maintain the integrity of the dataset.
- All categorical data is processed correctly (e.g., encoding gender).

### **2. Data Transformation**:
- The dataset columns are checked for correct data types (e.g., numerical values for age, income, and spending score).
- We also ensure that the dataset is cleaned and ready for further exploration, especially for visualizations.

## **Exploratory Data Analysis (EDA)**

The following analyses are performed:

### **1. Summary Statistics**:
- **Descriptive statistics** like mean, median, and standard deviation are calculated for numerical columns (age, annual income, spending score).

### **2. Visualizing Data**:
- **Histograms** for age, annual income, and spending score to understand their distributions.
- **Scatter plot** to explore relationships between annual income and spending score.
- **Boxplot** to analyze how spending behavior varies between genders.
- **Heatmap** to visualize the correlation matrix for numerical features.

### **3. Customer Segmentation Using KMeans**:
- **KMeans Clustering** is used to segment customers based on age, income, and spending score.
- The dataset is scaled using `StandardScaler` to normalize the values before applying KMeans.
- The final result shows distinct customer clusters that help understand customer segments with similar behaviors.

## **Clustering Results**:
The KMeans algorithm identifies four main customer segments. Each segment represents a group of customers who share similar characteristics such as income levels, age, and spending score. These segments can be used to target marketing strategies more effectively.

The **visualization of clusters** helps to understand how customers are distributed across different groups and how their characteristics differ.

## **Results & Insights**
The analysis provides the following key insights:
1. **Age and Spending Habits**: The analysis shows that younger customers tend to have higher spending scores, but with lower incomes.
2. **Income and Spending Behavior**: Higher income correlates with a higher spending score, but the spending behavior can vary significantly across different income groups.
3. **Gender-based Behavior**: Male and female customers have different spending patterns, which can be useful in targeting specific products and services.

## **Usage and Applications**
- This analysis can be used for **targeted marketing strategies**: By identifying customer segments, businesses can tailor their marketing efforts to specific groups.
- **Customer Retention**: Understanding customer behavior patterns helps in improving customer retention and offering personalized experiences.
- **Product Recommendations**: The clustering of customers based on their preferences can help recommend products more effectively.

## **Future Improvements**
- **Advanced Clustering Techniques**: The project currently uses KMeans, but exploring other techniques like DBSCAN or hierarchical clustering might provide better results for more complex data.
- **Prediction Models**: Implementing machine learning models such as regression or classification to predict spending behavior based on customer demographics.
- **Time-based Analysis**: Analyzing customers' behavior over time can offer deeper insights, especially with transactional data.

## **Contributing**
We welcome contributions from the open-source community. If you want to contribute to this project:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-name`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature-name`).
5. Submit a pull request.

## **License**
This project is licensed under the MIT License 

## **Acknowledgments**
- **Pandas**, **Matplotlib**, **Seaborn**, and **Scikit-learn** are used for data processing and analysis.
- This project is inspired by the **Mall Customers Dataset** and aims to provide insights for retail businesses seeking to understand consumer behavior.


