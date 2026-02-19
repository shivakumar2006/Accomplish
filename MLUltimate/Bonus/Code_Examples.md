# Machine Learning Code Examples 💻

**Runnable Python Implementations of Key Algorithms**

---

## Setup Instructions

```bash
# Create virtual environment
python3 -m venv ml_env
source ml_env/bin/activate  # On Windows: ml_env\Scripts\activate

# Install required packages
pip install numpy pandas scikit-learn matplotlib jupyter tensorflow keras pytorch torchvision
```

---

## 1. Linear Regression

### Concept
Fit a line to data: y = mx + b

### Code Example

```python
import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

# Generate sample data
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([2, 4, 5, 4, 5])

# Create and train model
model = LinearRegression()
model.fit(X, y)

# Make predictions
predictions = model.predict(X)

# Print results
print(f"Slope: {model.coef_[0]:.2f}")
print(f"Intercept: {model.intercept_:.2f}")
print(f"Predictions: {predictions}")
print(f"Score (R²): {model.score(X, y):.2f}")

# Visualize
plt.scatter(X, y, color='blue', label='Actual')
plt.plot(X, predictions, color='red', label='Predicted')
plt.legend()
plt.show()
```

---

## 2. Logistic Regression (Classification)

### Concept
Binary classification using sigmoid function (probability 0-1)

### Code Example

```python
from sklearn.linear_model import LogisticRegression
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix

# Load data
iris = load_iris()
X = iris.data[:, :2]  # Use first 2 features
y = (iris.target == 0).astype(int)  # Binary: setosa vs others

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

# Train model
model = LogisticRegression()
model.fit(X_train, y_train)

# Evaluate
y_pred = model.predict(X_test)
print(f"Accuracy: {accuracy_score(y_test, y_pred):.2f}")
print(f"Confusion Matrix:\n{confusion_matrix(y_test, y_pred)}")

# Get probability predictions
probabilities = model.predict_proba(X_test)
print(f"First 5 probabilities:\n{probabilities[:5]}")
```

---

## 3. Decision Trees

### Concept
Recursive splitting to create interpretable decision rules

### Code Example

```python
from sklearn.tree import DecisionTreeClassifier, plot_tree
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split

# Create sample data
X, y = make_classification(
    n_samples=100, n_features=4, n_informative=3,
    n_redundant=0, random_state=42
)

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

# Train decision tree
tree = DecisionTreeClassifier(max_depth=4, random_state=42)
tree.fit(X_train, y_train)

# Evaluate
print(f"Train Accuracy: {tree.score(X_train, y_train):.2f}")
print(f"Test Accuracy: {tree.score(X_test, y_test):.2f}")

# Feature importance
print(f"Feature Importance: {tree.feature_importances_}")

# Visualize tree
plot_tree(tree, feature_names=[f'Feature {i}' for i in range(4)])
plt.show()
```

---

## 4. Random Forest

### Concept
Ensemble of decision trees with voting/averaging

### Code Example

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import cross_val_score

# Load data
data = load_breast_cancer()
X, y = data.data, data.target

# Create model
rf = RandomForestClassifier(
    n_estimators=100,  # Number of trees
    max_depth=10,
    random_state=42,
    n_jobs=-1  # Use all processors
)

# Cross-validation
scores = cross_val_score(rf, X, y, cv=5)
print(f"CV Scores: {scores}")
print(f"Mean CV Score: {scores.mean():.3f} (+/- {scores.std():.3f})")

# Feature importance
rf.fit(X, y)
importances = rf.feature_importances_
top_5_features = np.argsort(importances)[-5:]
print(f"Top 5 important features: {top_5_features}")
```

---

## 5. K-Means Clustering

### Concept
Partition data into K clusters with minimal within-cluster distance

### Code Example

```python
from sklearn.cluster import KMeans
from sklearn.datasets import make_blobs
import matplotlib.pyplot as plt

# Create sample data
X, y_true = make_blobs(
    n_samples=300, centers=3,
    n_features=2, random_state=42
)

# K-Means clustering
kmeans = KMeans(n_clusters=3, n_init=10, random_state=42)
clusters = kmeans.fit_predict(X)

# Evaluate using Silhouette Score
from sklearn.metrics import silhouette_score
silhouette = silhouette_score(X, clusters)
print(f"Silhouette Score: {silhouette:.2f}")  # Closer to 1 is better

# Visualize
plt.scatter(X[:, 0], X[:, 1], c=clusters, cmap='viridis')
plt.scatter(kmeans.cluster_centers_[:, 0],
            kmeans.cluster_centers_[:, 1],
            marker='X', s=200, c='red', label='Centroids')
plt.legend()
plt.show()
```

---

## 6. Neural Network (PyTorch)

### Concept
Multi-layer perceptron for non-linear relationships

### Code Example

```python
import torch
import torch.nn as nn
from torch.optim import Adam
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# Prepare data
X, y = make_classification(n_samples=1000, n_features=20, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Scale features
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

# Convert to PyTorch tensors
X_train_t = torch.FloatTensor(X_train)
y_train_t = torch.LongTensor(y_train)
X_test_t = torch.FloatTensor(X_test)
y_test_t = torch.LongTensor(y_test)

# Define neural network
class NeuralNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(20, 64)  # Input -> Hidden
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(64, 32)  # Hidden -> Hidden
        self.fc3 = nn.Linear(32, 2)   # Hidden -> Output
    
    def forward(self, x):
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        x = self.relu(x)
        x = self.fc3(x)
        return x

# Create model, optimizer, loss
model = NeuralNet()
optimizer = Adam(model.parameters(), lr=0.001)
loss_fn = nn.CrossEntropyLoss()

# Train for 100 epochs
for epoch in range(100):
    # Forward pass
    output = model(X_train_t)
    loss = loss_fn(output, y_train_t)
    
    # Backward pass
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    
    if (epoch + 1) % 20 == 0:
        print(f"Epoch {epoch+1}, Loss: {loss.item():.4f}")

# Evaluate
with torch.no_grad():
    y_pred = model(X_test_t).argmax(dim=1)
    accuracy = (y_pred == y_test_t).float().mean()
    print(f"Test Accuracy: {accuracy:.2f}")
```

---

## 7. Convolutional Neural Network (TensorFlow/Keras)

### Concept
Specialized neural network for images with convolution and pooling

### Code Example

```python
import tensorflow as tf
from tensorflow import keras
from keras import layers
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

# Load MNIST-like data
digits = load_digits()
X, y = digits.data.reshape(-1, 8, 8, 1), digits.target

# Split and normalize
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
X_train = X_train.astype('float32') / 16.0
X_test = X_test.astype('float32') / 16.0

# Build CNN
model = keras.Sequential([
    layers.Conv2D(32, (3, 3), activation='relu', input_shape=(8, 8, 1)),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.Flatten(),
    layers.Dense(64, activation='relu'),
    layers.Dropout(0.5),
    layers.Dense(10, activation='softmax')
])

# Compile and train
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

history = model.fit(
    X_train, y_train,
    epochs=20,
    batch_size=32,
    validation_split=0.2,
    verbose=1
)

# Evaluate
test_loss, test_acc = model.evaluate(X_test, y_test)
print(f"Test Accuracy: {test_acc:.2f}")
```

---

## 8. Recurrent Neural Network (LSTM)

### Concept
Process sequences with memory using LSTM cells

### Code Example

```python
import numpy as np
from keras.models import Sequential
from keras.layers import LSTM, Dense, Dropout
from keras.preprocessing.sequence import pad_sequences

# Generate sequence data (simple pattern: predict next number)
def generate_sequences(n=1000, seq_len=10):
    X, y = [], []
    for i in range(n):
        x = np.random.rand(seq_len)
        X.append(x)
        y.append(x.sum() % 1)  # Target: sum modulo 1
    return np.array(X), np.array(y)

X, y = generate_sequences()

# Split data
split = int(0.8 * len(X))
X_train, X_test = X[:split], X[split:]
y_train, y_test = y[:split], y[split:]

# Build LSTM
model = Sequential([
    LSTM(64, input_shape=(10, 1), return_sequences=True),
    Dropout(0.2),
    LSTM(32),
    Dropout(0.2),
    Dense(1)
])

model.compile(optimizer='adam', loss='mse', metrics=['mae'])
model.fit(X_train, y_train, epochs=20, batch_size=32, verbose=1)

# Evaluate
mse = model.evaluate(X_test, y_test)
print(f"Test MSE: {mse:.4f}")
```

---

## 9. Support Vector Machine (SVM)

### Concept
Find optimal separating hyperplane, works with kernel trick for non-linear data

### Code Example

```python
from sklearn.svm import SVC
from sklearn.datasets import make_moons
from sklearn.model_selection import GridSearchCV
from sklearn.metrics import classification_report

# Create non-linear data
X, y = make_moons(n_samples=300, noise=0.15, random_state=42)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3)

# Hyperparameter tuning with Grid Search
param_grid = {
    'C': [0.1, 1, 10],
    'kernel': ['linear', 'rbf', 'poly'],
    'gamma': ['scale', 'auto']
}

svm = SVC()
grid_search = GridSearchCV(svm, param_grid, cv=5)
grid_search.fit(X_train, y_train)

print(f"Best parameters: {grid_search.best_params_}")
print(f"Best CV score: {grid_search.best_score_:.2f}")

# Evaluate best model
best_model = grid_search.best_estimator_
y_pred = best_model.predict(X_test)
print(classification_report(y_test, y_pred))
```

---

## 10. Principal Component Analysis (PCA)

### Concept
Reduce dimensions by finding directions of maximum variance

### Code Example

```python
from sklearn.decomposition import PCA
from sklearn.datasets import load_iris
import matplotlib.pyplot as plt

# Load data
iris = load_iris()
X = iris.data

# Apply PCA
pca = PCA(n_components=2)
X_reduced = pca.fit_transform(X)

print(f"Explained variance ratio: {pca.explained_variance_ratio_}")
print(f"Total variance explained: {pca.explained_variance_ratio_.sum():.2f}")

# Visualize
plt.scatter(X_reduced[:, 0], X_reduced[:, 1],
            c=iris.target, cmap='viridis')
plt.xlabel(f'PC1 ({pca.explained_variance_ratio_[0]:.1%})')
plt.ylabel(f'PC2 ({pca.explained_variance_ratio_[1]:.1%})')
plt.title('PCA of Iris Dataset')
plt.show()
```

---

## Tips for Running Examples

✅ **Use Jupyter**: Better for interactive learning and visualization

✅ **Modify parameters**: Change hyperparameters and see effects

✅ **Add visualization**: Plot data before and after model

✅ **Test edge cases**: Try extreme parameter values

✅ **Combine techniques**: Use preprocessing before modeling

✅ **Check documentation**: Read sklearn/PyTorch/TensorFlow docs

---

## Common Errors & Solutions

| Error | Solution |
|-------|----------|
| Shape mismatch | Reshape with `.reshape(-1, 1)` or check dimensions |
| Out of memory | Reduce batch size or use smaller dataset |
| NaN loss | Learning rate too high, normalize input data |
| Poor accuracy | More data, better features, different model |
| Slow training | Use GPU, reduce model size, fewer epochs |

---

**Now you have working code to learn from! Modify and experiment! 🚀**
