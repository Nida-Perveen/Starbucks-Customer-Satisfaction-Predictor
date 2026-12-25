# Starbucks Customer Satisfaction Predictor

## Project Overview
This project is a Machine Learning based system that predicts customer satisfaction at Starbucks using customer ordering patterns. The main goal of this project is to understand which factors make a customer happy or unhappy, so that a business can improve its service quality and customer experience.

## Problem Statement
In a competitive business like Starbucks, customer satisfaction is very important for repeat customers and brand loyalty. Manually understanding thousands of customer orders is difficult. This project uses Machine Learning to automatically predict the satisfaction score of a customer based on their order details.

## Dataset
The dataset used in this project is `starbucks_customer_ordering_patterns.csv`. It contains customer order records with the following important features:

- Total Spend ($)
- Order Channel (Mobile App, In-Store, Drive-Thru)
- Drink Category (Coffee, Refresher, Frappuccino, Tea, etc.)
- Store Location Type
- Day of Week
- Customer Segment (Regular, New, Loyal)
- Customer Satisfaction Score (Target Variable, 1 to 5)

## Technologies Used
- Python
- Pandas and NumPy for data handling
- Matplotlib and Seaborn for data visualization
- Scikit-learn for Machine Learning
- Google Colab and Kaggle for development
- Gradio for model deployment
- Hugging Face Spaces for live hosting
- GitHub for project hosting

## Project Workflow
1. Data Loading: The dataset was loaded and explored in Google Colab.
2. Data Cleaning: Missing values and unnecessary columns were handled.
3. Exploratory Data Analysis (EDA): Graphs and charts were made to understand customer ordering patterns.
4. Data Preprocessing: Categorical features were converted into numerical form using One-Hot Encoding.
5. Model Training: The data was divided into training and testing sets, and a Random Forest Classifier was trained.
6. Model Evaluation: The model was evaluated using Accuracy, Classification Report, and Confusion Matrix.
7. Deployment: The trained model was deployed as a live web application using Gradio on Hugging Face Spaces.

## Model Used
Random Forest Classifier was used in this project because it works well on tabular data, handles both numerical and categorical features, and gives better accuracy than a single Decision Tree.

## Deployment

The model was deployed as a live web application using Gradio on Hugging Face Spaces.

**Live App Link:** [Click here to try the app](https://huggingface.co/spaces/Nida-Perveen/Starbucks-Satisfaction-Predictor)

The app has two tabs:

**1. Predict Satisfaction**
The user enters:
- Total Spend
- Order Channel
- Drink Category
- Store Location Type
- Day of Week
- Customer Segment

After clicking the Submit button, the app instantly predicts the Customer Satisfaction Score out of 5. For example, the model predicted 5 / 5 satisfaction for a Mobile App order.

**2. Dashboard**
The dashboard shows visual charts of customer ordering patterns, including satisfaction score distribution, orders by order channel, orders by drink category, and average spend by customer segment.

## Results
The model successfully learned patterns from customer ordering data and was able to predict satisfaction levels. The Confusion Matrix and Classification Report were used to check the performance of the model for each satisfaction class from 1 to 5.

## Conclusion
This project demonstrates how Machine Learning can help businesses understand customer preferences, identify happy and unhappy customers, and make better data-driven decisions. A deployed model like this can be used by a company to improve service, offers, and overall customer experience.

## Future Work
- Add more features like wait time, weather, and time of day
- Try other models like XGBoost and compare accuracy
- Add more charts and filters to the dashboard

## Author
  Nida Perveen

## Author
Nida Malik
