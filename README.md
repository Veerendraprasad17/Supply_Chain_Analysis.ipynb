# Supply Chain Complete Analysis

## Project Overview
This project analyzes supply chain performance using Python. The notebook focuses on delivery delays, profitability, bottleneck detection, root-cause analysis, time-based delay patterns, and machine learning prediction for late delivery risk.

## Objectives
- Clean and prepare supply chain order data
- Analyze delivery delays and on-time delivery performance
- Identify bottlenecks by region, shipping mode, customer segment, department, and order status
- Compare profitability with delivery delay patterns
- Perform time-based analysis by month, day, and hour
- Build a machine learning model to predict late delivery risk

## Tools and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn / SMOTE
- Jupyter Notebook

## Key Analysis Performed
- Data cleaning and missing value check
- Duplicate record check
- Feature engineering:
  - Order processing time
  - Delay days
  - Delayed / not delayed flag
  - Order month, day, and hour
  - Profitability flag
- Profitability distribution analysis
- Delivery delay distribution analysis
- Bottleneck detection across business dimensions
- Root-cause analysis for late deliveries
- Time-based delay trend analysis
- Random Forest model for late delivery risk prediction

## Machine Learning Approach
A Random Forest Classifier was used to predict late delivery risk. Categorical features were encoded using frequency encoding, and SMOTE was applied to balance the training data.

## Business Value
This analysis helps supply chain teams:
- Understand where delivery delays are happening
- Identify high-risk order categories and regions
- Improve shipping and operational planning
- Reduce late delivery percentage
- Support data-driven decision-making using predictive modeling

## Files in This Repository
- `Supply_Chain_Complete_Analysis.ipynb` - Main Jupyter Notebook containing analysis and model building
- `README.md` - Project documentation
- `.gitignore` - Files to ignore while uploading to GitHub

## How to Run This Project
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/supply-chain-complete-analysis.git
   ```
2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
3. Open the notebook:
   ```bash
   jupyter notebook Supply_Chain_Complete_Analysis.ipynb
   ```
4. Update the dataset path inside the notebook before running:
   ```python
   df = pd.read_csv("DataCoSupplyChainDataset.csv", encoding="latin-1")
   ```

## Author
**Veerendra Prasad**

