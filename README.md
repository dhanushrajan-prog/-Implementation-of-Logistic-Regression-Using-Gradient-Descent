# Implementation-of-Logistic-Regression-Using-Gradient-Descent

## AIM:
To write a program to implement the the Logistic Regression Using Gradient Descent.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Start the program.<br>

2.Data preprocessing:<br>

3.Cleanse data,handle missing values,encode categorical variables.<br>

4.Model Training:Fit logistic regression model on preprocessed data.<br>

5.Model Evaluation:Assess model performance using metrics like accuracyprecisioon,recall.<br>

6.Prediction: Predict placement status for new student data using trained model.<br>

7.End the program.<br>

## Program:
```
/*
Program to implement the the Logistic Regression Using Gradient Descent.
Developed by: DHANUSH RAJAN.T
RegisterNumber: 25013743




import pandas as pd
data=pd.read_csv("Employee.csv")

data.head()

data.info()

data.isnull().sum()

data["left"].value_counts ()

from sklearn.preprocessing import LabelEncoder
le=LabelEncoder()

data["salary"]=le. fit_transform(data["salary"])
data.head()

x=data[["satisfaction_level", "last_evaluation", "number_project", "average_montly_hours",
"time_spend_company", "Work_accident", "promotion_last_5years","salary"]]
x. head()

y=data["left"]

from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test=train_test_split(x, y, test_size=0.2,random_state=100)

from sklearn.tree import DecisionTreeClassifier
dt=DecisionTreeClassifier(criterion="entropy")
dt. fit(x_train, y_train)
y_pred=dt.predict(x_test)

from sklearn import metrics
accuracy=metrics. accuracy_score(y_test, y_pred)
accuracy

0.9843333333333333

dt.predict([[0.5,0.8,9,260,6,0,1,2]])

*/
```

## Output:
![logistic regression using gradient descent](sam.png)
<img width="1022" height="370" alt="image" src="https://github.com/user-attachments/assets/1d496aeb-d0c9-4a1c-8cc3-caed34a4a818" />


## Result:
Thus the program to implement the the Logistic Regression Using Gradient Descent is written and verified using python programming.

