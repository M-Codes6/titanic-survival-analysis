# Titanic Survival Analysis

## Objective
Analyze passenger data and predict survival probability using Machine Learning.

---

## Dataset Description
The dataset contains passenger attributes:

- **Age**
- **Sex**
- **Passenger Class**
- **Fare**
- **Family Relations**

**Target Variable:** Survived (0 = No, 1 = Yes)

---

## Key Insights
- **Females had significantly higher survival rate**
- **First class passengers were safer than third class**
- **Adult males in lower class had the lowest survival probability**
- **Family size influenced survival chances**

---

## Model Used
**Logistic Regression**

**Reason:**
The dataset shows gradual survival trends rather than strict rule-based patterns.  
Model produced stable results during cross-validation.

---

## Evaluation
- Accuracy ≈ **80%**
- Recall prioritized to avoid missing potential survivors

---

## Practical Recommendation
Rescue priority should be:

1. Women
2. Children
3. Higher-class passengers
4. Adult males in lower class last

---

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Scikit-learn
