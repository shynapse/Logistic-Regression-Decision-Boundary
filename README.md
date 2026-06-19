# Logistic Regression Decision Boundary

A beginner-friendly Machine Learning project demonstrating how Logistic Regression classifies data and creates a decision boundary.

## Project Overview

This project uses a synthetic binary classification dataset generated with Scikit-learn and trains a Logistic Regression model to separate two classes.

The main goal is to understand:

- Binary Classification
- Train/Test Split
- Feature Scaling with StandardScaler
- Logistic Regression
- Model Evaluation using Accuracy
- Decision Boundary Visualization
- Meshgrid and Contour Plotting

---

## Dataset

The dataset is generated using:

```python
make_classification(
    n_samples=200,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_classes=2,
    random_state=42
)
```

Dataset characteristics:

- 200 samples
- 2 features
- 2 classes

Using only two features allows us to visualize the model's decision boundary.

---

## Workflow

### 1. Generate Synthetic Data

Create a binary classification dataset.

### 2. Train/Test Split

- Training Set: 80%
- Testing Set: 20%

### 3. Feature Scaling

Standardize features using:

```python
StandardScaler()
```

### 4. Train Logistic Regression

```python
LogisticRegression()
```

### 5. Evaluate Model

Measure classification performance using accuracy.

### 6. Visualize Decision Boundary

Generate a mesh grid and classify every point in the feature space to visualize how the model separates the classes.

---

## Results

Accuracy:

```text
80%
```

Decision Boundary Visualization:

![Decision Boundary](images/decision_boundary.png)

---

## Understanding the Plot

### Background Colors

The colored regions represent the class predicted by the model.

### Data Points

- ● Training samples
- ✖ Testing samples

### Decision Boundary

The line separating the colored regions is the decision boundary learned by Logistic Regression.

Since Logistic Regression is a linear classifier, the boundary is approximately a straight line.

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn

---

## Future Improvements

Planned extensions:

- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Trees
- Random Forest
- Non-linear Decision Boundaries
- Model Comparison Dashboard

---

## Learning Outcome

This project helped me understand:

- How classification works
- Why feature scaling is important
- How Logistic Regression learns
- How decision boundaries are created
- How to visualize model predictions

---

## By SHYN

Built as part of my AI and Data Science learning journey.
