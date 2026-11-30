# Fundamentals of AI

Concise study reference for AI engineering and AI security. Organized around the public HTB Academy Fundamentals of AI syllabus; explanations are independent summaries of standard concepts, not a reproduction of the paid module. Mathematical notation is covered separately.

## 1. AI, Machine Learning and Deep Learning

- **AI:** the broader field of systems that perform tasks involving reasoning, perception, planning or decision-making.
- **ML:** learning patterns or decision rules from data rather than explicitly programming every rule.
- **Deep learning:** ML based on multilayer neural networks that learn representations.
- **Training:** adjusting model parameters using data and an objective.
- **Inference:** using a trained model on new inputs.
- **Generalization:** performing well on unseen data; overfitting occurs when a model learns training-specific patterns that do not generalize.

## 2. Supervised Learning

Learns a mapping from inputs to known targets. Regression predicts continuous values; classification predicts categories.

| Algorithm | Main idea | Strengths / limitations |
|---|---|---|
| Linear regression | Fits a linear relationship to predict a continuous target. | Interpretable; limited for nonlinear relationships without feature transformations. |
| Logistic regression | Maps a linear score to class probabilities using a sigmoid (binary) or a multiclass extension. | Efficient classification baseline; limited decision boundary. |
| Decision trees | Recursively split data according to feature-based rules. | Interpretable and nonlinear; deep trees can overfit. |
| Naive Bayes | Uses class priors and feature likelihoods, assuming conditional feature independence. | Fast and useful for text; independence assumption can be unrealistic. |
| Support vector machines (SVMs) | Find a maximum-margin decision boundary; kernels enable nonlinear boundaries. | Effective in high-dimensional spaces; kernel methods can scale poorly. |

Security applications: spam detection, malware classification and malicious traffic classification.

## 3. Unsupervised Learning

Finds structure in data without target labels.

| Technique | Main idea | Limitations |
|---|---|---|
| K-means clustering | Iteratively assigns samples to their nearest centroid and updates centroids. | Requires a chosen number of clusters; sensitive to scaling, initialization and outliers. |
| Principal component analysis (PCA) | Projects data onto orthogonal directions of maximum variance. | Linear; high variance does not necessarily mean high predictive relevance. |
| Anomaly detection | Identifies observations that deviate from expected patterns. | Unusual behavior is not necessarily malicious; thresholds affect false positives. |

Security applications: network anomaly detection, behavioral profiling and discovering unusual activity without labeled attack data.

## 4. Reinforcement Learning

An agent interacts with an environment, observes states, selects actions and receives rewards. The goal is to maximize expected cumulative reward rather than simply imitate labeled examples.

- **Policy:** strategy for selecting actions.
- **Value function:** expected future reward from a state or state-action pair.
- **Exploration:** trying unfamiliar actions to acquire information.
- **Exploitation:** choosing actions currently believed to be beneficial.

| Algorithm | Approach |
|---|---|
| Q-learning | Off-policy temporal-difference learning; updates action values using the best estimated next action, regardless of the action actually selected. |
| SARSA | On-policy temporal-difference learning; updates using the next action actually selected by the behavior policy. |

The distinction matters when exploration changes the risk of a policy. Reward design is security-relevant because a poorly specified objective can encourage unintended behavior.

## 5. Deep Learning

Neural networks transform inputs through layers of trainable weights and nonlinear activations. Training typically uses a loss function, backpropagation to compute gradients, and an optimizer to update parameters.

| Architecture | Mechanism | Typical use / limitation |
|---|---|---|
| Perceptron | Single weighted decision unit with a threshold. | Binary classification; cannot represent nonlinearly separable functions such as XOR. |
| Multilayer perceptron (MLP) | Stack of fully connected layers with nonlinear activations. | General nonlinear function approximation; does not inherently exploit spatial or sequential structure. |
| Convolutional neural network (CNN) | Shared local filters extract spatial patterns; deeper layers combine features. | Images, audio and spatial data; local operations alone have limited global context. |
| Recurrent neural network (RNN) | Maintains a hidden state updated across sequence positions. | Sequential data and time series; vanilla RNNs struggle with long-range dependencies. |
| LSTM / GRU | Gated recurrent architectures that control information retention and updates. | Improve long-range sequence learning; sequential computation limits parallelism. |

### Training concepts

- **Activation functions:** nonlinear transformations such as ReLU, sigmoid and tanh.
- **Loss functions:** quantify prediction error (e.g., cross-entropy for classification, MSE for regression).
- **Backpropagation:** computes gradients through the computational graph; an optimizer applies updates.
- **Regularization:** techniques such as weight decay, dropout and early stopping reduce overfitting.
- **Validation:** evaluates model choices on held-out data; a separate test set estimates final generalization.

## 6. Generative AI

Generative models learn patterns in data to produce new samples, such as text, images or audio. Unlike classifiers, their main objective is generation rather than assigning labels.

### Large Language Models (LLMs)

- **Tokenization:** converts text into discrete tokens.
- **Embeddings:** map tokens to learned vector representations.
- **Transformers:** use attention to combine information across positions; positional information encodes sequence order.
- **Self-attention:** computes context-dependent representations by weighting relationships between tokens.
- **Autoregressive generation:** common decoder-only LLMs predict successive tokens conditioned on preceding context.
- **Pretraining:** learns broad language patterns; post-training can improve instruction following or other desired behaviors.
- **Decoding:** greedy selection or sampling controls token selection; temperature and top-p affect diversity.

LLMs generate plausible outputs, not guaranteed factual or authorized ones. Attention and fluent responses are not substitutes for verification or access control.

### Diffusion Models

- A forward process gradually adds noise to training samples.
- A learned reverse process estimates how to remove noise (or an equivalent prediction target).
- During generation, iterative denoising transforms noise into a sample; conditioning can guide generation.
- Latent diffusion performs much of this process in a compressed representation to reduce computation.

Common applications include image generation and editing. Sampling is often more computationally expensive than a single forward pass.

## 7. AI Security Connections (additional study notes)

| Concept | Security relevance |
|---|---|
| Training data | Integrity and provenance matter; poisoning can alter learned behavior. |
| Model inference | Input manipulation can cause erroneous predictions or unexpected outputs. |
| Model parameters and gradients | Access level affects what an adversarial evaluation can reveal. |
| Classifiers and anomaly detectors | False positives, false negatives and distribution shifts affect security reliability. |
| LLMs | Untrusted context and instructions can affect generated outputs; tool permissions must be enforced externally. |
| Reinforcement learning | Reward misspecification can lead to undesirable policies. |
| Model privacy | Models may memorize or reveal information about their training data. |

## References

- [HTB Academy — Fundamentals of AI (public syllabus)](https://academy.hackthebox.com/course/preview/fundamentals-of-ai)
- [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [Sutton and Barto — Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)
- [Deep Learning — Goodfellow, Bengio and Courville](https://www.deeplearningbook.org/)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239)
