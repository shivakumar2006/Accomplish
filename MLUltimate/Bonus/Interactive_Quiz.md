# Interactive Machine Learning Quiz 🎯

**20 Multiple Choice Questions with Difficulty Levels**

---

## How to Use This Quiz

- **Test yourself** after reading each section
- **Mix difficulties** - don't just do beginner
- **Score tracking** - keep track of correct answers
- **Review wrong answers** - understand the concept
- **Retake periodically** - spacing improves memory

**Scoring Guide**:
- 15-20: Expert level! ⭐⭐⭐
- 12-14: Advanced proficiency ⭐⭐
- 9-11: Good understanding ⭐
- 6-8: Review needed
- <6: Study more before moving on

---

## BEGINNER LEVEL (Easy Concepts)

### Question 1 (Difficulty: ⭐)
**What is the main goal of supervised learning?**

A) Find patterns in unlabeled data  
B) Learn from labeled input-output pairs to make predictions  
C) Maximize cumulative reward  
D) Compress data to fewer dimensions

**Answer: B** - Supervised learning specifically uses labeled data (input-output pairs) to learn a mapping function.

---

### Question 2 (Difficulty: ⭐)
**Which of these is an example of classification?**

A) Predicting house prices  
B) Recommending movies  
C) Identifying if an email is spam or not  
D) Clustering customers by behavior

**Answer: C** - Classification predicts categories (spam/not spam). A is regression, B is recommendation, D is clustering.

---

### Question 3 (Difficulty: ⭐)
**What does "overfitting" mean?**

A) The model is too simple for the data  
B) The model learns training data too well and fails on new data  
C) The model uses too few features  
D) The model has not been trained enough

**Answer: B** - Overfitting is learning training data too well, including noise, causing poor generalization.

---

### Question 4 (Difficulty: ⭐)
**Which learning paradigm does NOT require labeled data?**

A) Supervised learning  
B) Reinforcement learning  
C) Unsupervised learning  
D) All require labels

**Answer: C** - Unsupervised learning finds patterns in unlabeled data (clustering, PCA, etc.).

---

### Question 5 (Difficulty: ⭐)
**What is a decision tree?**

A) A neural network with many layers  
B) A model that makes decisions using yes/no questions  
C) A method to reduce dimensions  
D) A type of clustering algorithm

**Answer: B** - Decision trees recursively split data using yes/no questions at each node.

---

## INTERMEDIATE LEVEL (Moderate Concepts)

### Question 6 (Difficulty: ⭐⭐)
**What is the bias-variance tradeoff?**

A) Simple models have high bias and low variance; complex models have low bias and high variance  
B) You can minimize both bias and variance simultaneously  
C) Bias and variance are unrelated  
D) Variance is always more important than bias

**Answer: A** - This is the fundamental tradeoff: simple models underfit (high bias), complex models overfit (high variance).

---

### Question 7 (Difficulty: ⭐⭐)
**In cross-validation with K=5, how many times is the model trained?**

A) 1  
B) 5  
C) 25  
D) It depends on data size

**Answer: B** - K-fold cross-validation trains K different models, each on K-1 folds and tests on 1 fold.

---

### Question 8 (Difficulty: ⭐⭐)
**What does backpropagation do in neural networks?**

A) Computes how much each weight contributed to the error  
B) Moves data backwards through the network  
C) Prevents the network from overfitting  
D) Initializes the network weights

**Answer: A** - Backpropagation uses the chain rule to compute gradients for each weight efficiently.

---

### Question 9 (Difficulty: ⭐⭐)
**What is the purpose of regularization?**

A) Make the model train faster  
B) Reduce model complexity to prevent overfitting  
C) Increase model accuracy  
D) Handle missing data

**Answer: B** - Regularization (L1, L2, dropout) penalizes model complexity to prevent overfitting.

---

### Question 10 (Difficulty: ⭐⭐)
**Which metric is best for imbalanced datasets (99% class A, 1% class B)?**

A) Accuracy  
B) Precision and Recall  
C) Total error rate  
D) Training loss

**Answer: B** - With imbalanced data, accuracy is misleading. Use precision/recall or F1-score to focus on minority class.

---

### Question 11 (Difficulty: ⭐⭐)
**What do convolutional layers do in CNNs?**

A) Classify entire images  
B) Detect local features using filters that slide across input  
C) Reduce the dimensionality of data  
D) Generate new images

**Answer: B** - Convolution applies learned filters to detect local patterns (edges, textures, shapes).

---

### Question 12 (Difficulty: ⭐⭐)
**What is transfer learning?**

A) Moving models between computers  
B) Applying knowledge from one task to help learning on another task  
C) Transferring data between databases  
D) Converting TensorFlow models to PyTorch

**Answer: B** - Transfer learning reuses learned features from one domain/task for another, reducing data requirements.

---

## ADVANCED LEVEL (Complex Concepts)

### Question 13 (Difficulty: ⭐⭐⭐)
**In the Transformer architecture, what is the attention mechanism's main purpose?**

A) Reduce the model size  
B) Allow the model to focus on different parts of input when processing each token  
C) Speed up training time  
D) Prevent vanishing gradients

**Answer: B** - Attention computes a weighted combination of all positions, allowing the model to focus on relevant parts.

---

### Question 14 (Difficulty: ⭐⭐⭐)
**What is the key difference between L1 and L2 regularization?**

A) L1 is faster than L2  
B) L1 is for classification, L2 is for regression  
C) L1 encourages sparsity (zero weights), L2 encourages small weights  
D) There is no difference

**Answer: C** - L1 penalty |w| creates exact zeros (feature selection), L2 penalty w² just shrinks weights.

---

### Question 15 (Difficulty: ⭐⭐⭐)
**In GANs, what is the relationship between the generator and discriminator?**

A) They cooperate to improve the model  
B) They compete: generator tries to fool discriminator, discriminator tries to catch fakes  
C) They are used for different tasks  
D) The discriminator trains the generator directly

**Answer: B** - GANs use adversarial training: generator creates fakes, discriminator distinguishes real from fake.

---

### Question 16 (Difficulty: ⭐⭐⭐)
**What is the main challenge with LSTMs compared to simple RNNs?**

A) LSTMs are slower  
B) Simple RNNs suffer from vanishing gradients on long sequences; LSTMs solve this with gating  
C) LSTMs can't process sequential data  
D) There is no difference in capability

**Answer: B** - LSTMs use forget/input/output gates to manage information flow, solving the vanishing gradient problem.

---

### Question 17 (Difficulty: ⭐⭐⭐)
**In meta-learning (MAML), what is being learned?**

A) New classes of objects  
B) How to quickly adapt to new tasks with few examples  
C) The optimal hyperparameters  
D) How to compress data

**Answer: B** - MAML learns an initialization that can be quickly fine-tuned to new tasks (learning to learn).

---

### Question 18 (Difficulty: ⭐⭐⭐)
**What is the difference between parametric and non-parametric models?**

A) Parametric models are always better  
B) Parametric models have fixed number of parameters; non-parametric scale with data  
C) Non-parametric models can't use parameters  
D) They are the same thing with different names

**Answer: B** - Parametric (linear regression): fixed params. Non-parametric (KNN): params grow with data.

---

### Question 19 (Difficulty: ⭐⭐⭐)
**In federated learning, why is communication efficiency critical?**

A) Servers are unreliable  
B) Model updates are sent instead of raw data (privacy), but communication is expensive  
C) Internet is slow  
D) To prevent model theft

**Answer: B** - Federated learning trains on client devices and sends updates to server, not raw data, but this requires many communication rounds.

---

### Question 20 (Difficulty: ⭐⭐⭐)
**What does "interpretability" mean in ML, and why does it matter?**

A) Making models train faster  
B) Understanding and explaining model decisions; matters for trust, regulation, debugging  
C) Making models more complex  
D) The same as accuracy

**Answer: B** - Interpretability explains how models make decisions, crucial for deployed systems, medical/legal applications, and debugging.

---

## Quiz Summary

### Your Score Tracker

Copy this table and fill it in:

| Question | Level | Your Answer | Correct | Review? |
|----------|-------|------------|---------|---------|
| 1 | ⭐ | | B | |
| 2 | ⭐ | | C | |
| 3 | ⭐ | | B | |
| 4 | ⭐ | | C | |
| 5 | ⭐ | | B | |
| 6 | ⭐⭐ | | A | |
| 7 | ⭐⭐ | | B | |
| 8 | ⭐⭐ | | A | |
| 9 | ⭐⭐ | | B | |
| 10 | ⭐⭐ | | B | |
| 11 | ⭐⭐ | | B | |
| 12 | ⭐⭐ | | B | |
| 13 | ⭐⭐⭐ | | B | |
| 14 | ⭐⭐⭐ | | C | |
| 15 | ⭐⭐⭐ | | B | |
| 16 | ⭐⭐⭐ | | B | |
| 17 | ⭐⭐⭐ | | B | |
| 18 | ⭐⭐⭐ | | B | |
| 19 | ⭐⭐⭐ | | B | |
| 20 | ⭐⭐⭐ | | B | |

---

## Interpreting Your Results

### 18-20 Correct (90-100%)
🏆 **Expert Level!** You have mastery of ML concepts. Consider:
- Advanced research topics
- Teaching others
- Contributing to open-source
- Reading research papers

### 15-17 Correct (75-85%)
🌟 **Advanced Proficiency!** You understand most concepts well. Focus on:
- Those few wrong answers (dig deeper)
- Applied projects using these concepts
- More complex algorithms

### 12-14 Correct (60-74%)
⭐ **Good Understanding!** You have solid foundation. Work on:
- Weaker concepts (review + code)
- More intermediate level questions
- Combining concepts in projects

### 9-11 Correct (45-59%)
📚 **Review Needed!** Strengthen your foundation:
- Go back to theory sections
- More code examples
- Slower, deeper learning
- Ask for help in communities

### <9 Correct (<45%)
💪 **Keep Learning!** This is a journey:
- Beginner level is fine, focus there
- Code along with examples more
- Don't rush, understanding takes time
- Join study groups for support

---

## Advanced Quiz Variations

### Scenario Questions (Apply Concepts)

**Scenario 1**: You have 100 labeled images of cats and 10,000 unlabeled images. What approach would you use?
**Answer**: Transfer learning - pre-train on unlabeled data, fine-tune on labeled. Or semi-supervised learning.

**Scenario 2**: Your model has 95% accuracy on training data but 70% on test data. What's happening?
**Answer**: Severe overfitting. Solutions: more data, regularization, simpler model, more cross-validation.

**Scenario 3**: You need to classify text, but accuracy on minority class is terrible. What metrics should you check?
**Answer**: Precision and recall (or F1-score), not accuracy. Confusion matrix shows the imbalance problem.

---

## Quiz Mastery Tips

✅ **Understand why answers are correct**: Don't just memorize A, B, C

✅ **Review wrong answers**: They reveal weak concepts

✅ **Mix difficulties**: Don't stay in comfort zone

✅ **Retake after weeks**: Spacing improves retention

✅ **Explain answers aloud**: Forces deeper understanding

✅ **Create your own questions**: Teaching solidifies knowledge

---

**Ready to test your knowledge? Start with Beginner level and work up! 🚀**
