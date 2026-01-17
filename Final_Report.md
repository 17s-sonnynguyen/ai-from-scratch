# Artificial Intelligence From Scratch:
## A Comparative Study of Linear Regression and Logistic Regression

---

## 1. Introduction

Artificial Intelligence and Machine Learning algorithms are often used through high-level libraries
such as scikit-learn or TensorFlow. While these tools are powerful, they hide the underlying mathematics
and optimization processes that drive learning.

The goal of this project is to **build and understand core AI algorithms from scratch**, using only
basic Python constructs (lists, loops, math operations). Specifically, this project implements:

- Linear Regression (for regression tasks)
- Logistic Regression (for classification tasks)

Both models are trained using **gradient descent**, evaluated using appropriate metrics,
and analyzed using visualizations to extract meaningful insights.

---

## 2. Problem Formulation

Although Linear Regression and Logistic Regression share similar mathematical foundations,
they solve fundamentally different problems:

| Model | Task Type | Output |
|------|----------|--------|
| Linear Regression | Regression | Continuous value |
| Logistic Regression | Classification | Probability / Class (0 or 1) |

To ensure fairness and consistency, both models are trained on the **same feature dataset (X)**,
but with **different target labels** derived from the same hidden data-generating process.

---

## 3. Dataset Generation

A synthetic dataset was generated to allow full control over the data properties.

### Features
- Each sample contains multiple features drawn from a uniform distribution.
- A hidden linear function generates an underlying score.

### Targets
- **Regression target (`y_reg`)**: a noisy continuous value based on the hidden score.
- **Classification target (`y_clf`)**: a binary label sampled probabilistically using a sigmoid function.

This approach allows both models to learn from the same underlying structure while solving
their appropriate task.

---

## 4. Data Preprocessing

### Train/Test Split
- 80% training data
- 20% testing data

### Feature Scaling
All features are standardized using:

\[
x' = \frac{x - \mu}{\sigma}
\]

Feature scaling is essential for gradient descent, improving convergence speed and stability.

---

## 5. Linear Regression

### Model
\[
\hat{y} = w \cdot x + b
\]

### Loss Function (Mean Squared Error)
\[
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i)^2
\]

### Optimization
- Gradient Descent
- Parameters updated iteratively using loss gradients

### Evaluation Metrics
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- \(R^2\) Score

### Visual Analysis
- Training loss curve
- Predicted vs Actual values
- Residual plots

---

## 6. Logistic Regression

### Model
\[
p = \sigma(w \cdot x + b)
\]

where \(\sigma(z)\) is the sigmoid function.

### Loss Function (Binary Cross-Entropy)
\[
\text{BCE} = -\frac{1}{n} \sum_{i=1}^{n} \left[y_i \log(p_i) + (1 - y_i)\log(1 - p_i)\right]
\]

### Optimization
- Gradient Descent
- Probabilistic predictions converted to class labels via a threshold

### Evaluation Metrics
- Binary Cross-Entropy (Log Loss)
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Visual Analysis
- Training loss curve
- Confusion matrix
- Predicted probability distributions

---

## 7. Experiments and Insights

Several experiments were conducted to better understand model behavior:

### Effect of Noise
As noise in the dataset increases:
- Linear regression shows higher RMSE and lower \(R^2\)
- Logistic regression shows lower accuracy and higher log loss

### Importance of Feature Scaling
Without standardization:
- Gradient descent converges slower
- Models may fail to converge for higher learning rates

### Learning Rate Sensitivity
- Too small: very slow convergence
- Too large: unstable training or divergence

These experiments highlight the importance of optimization choices in AI systems.

---

## 8. Comparison Summary

| Aspect | Linear Regression | Logistic Regression |
|------|------------------|---------------------|
| Task | Regression | Classification |
| Output | Continuous | Probability / Class |
| Loss | MSE | Binary Cross-Entropy |
| Metrics | RMSE, MAE, R² | Accuracy, F1, BCE |
| Interpretability | High | High |

The models are not compared to determine which is “better,” but rather to understand
how similar mathematical foundations lead to different learning behaviors.

---

## 9. Conclusion

This project demonstrates that Artificial Intelligence algorithms are fundamentally
mathematical optimization procedures.

By implementing Linear Regression and Logistic Regression from scratch, the following
key insights were gained:

- Gradient descent is the core learning mechanism
- Loss functions define learning behavior
- Feature scaling is critical for stable optimization
- Visualization provides essential diagnostic insight

This project builds a strong foundation for more advanced AI and machine learning methods.

---

## 10. Future Work

Potential extensions include:
- Regularization (L1 / L2)
- Multiclass logistic regression
- Batch vs stochastic gradient descent
- Real-world datasets