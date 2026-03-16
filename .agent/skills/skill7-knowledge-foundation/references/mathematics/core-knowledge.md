# Mathematics — Core Knowledge for Virtual AGI

## Probability Theory — Foundation of Uncertainty

### Bayes Theorem
P(A|B) = P(B|A) * P(A) / P(B)
Prior belief + new evidence = updated belief.
Every confidence score in Virtual AGI must follow Bayesian updating.

### Confidence Scores as Probabilities
They must sum to 1 across exhaustive alternatives.
They must update via Bayes theorem when new evidence arrives.
They cannot be arbitrary numbers — they must be calibrated to actual accuracy.

IMPLEMENTATION:
When new evidence E arrives for hypothesis H:
posterior = likelihood * prior / normalizer
confidence_tracker.py must implement genuine Bayesian updating.

## Information Theory (Shannon 1948)

### Entropy
H(X) = -sum(p(x) * log2(p(x)))
Entropy measures uncertainty/information content.
High entropy = high uncertainty = more information needed.
Low entropy = high certainty = already well-known.

IMPLEMENTATION: 
Use entropy to measure knowledge gaps in specific domains.
High-entropy domains = priority for learning.
Consolidation reduces entropy by organizing and connecting knowledge.

### Mutual Information
I(X;Y) = H(X) - H(X|Y)
How much does knowing Y reduce uncertainty about X?
Used to measure how much a new experience reduces knowledge uncertainty.

IMPLEMENTATION:
When learning from experience, compute mutual information between
the experience and existing knowledge. High MI = high learning value.

## Linear Algebra — Foundation of Representations

### Vector Spaces and Embeddings
All concepts, experiences, and memories are represented as vectors.
Similar meanings = similar vectors = small cosine distance.
Cosine similarity = dot(a,b) / (|a| * |b|)

### Why This Works
The distributional hypothesis: words with similar meanings occur in similar contexts.
This extends to: concepts that co-occur in similar situations have similar representations.

IMPLEMENTATION:
All embedding operations in vector_store.py must use cosine similarity.
Dimension = 384 (sentence-transformers/all-MiniLM-L6-v2 default).
Never use Euclidean distance for semantic similarity — use cosine.

### Matrix Operations
Transformer attention: Attention(Q,K,V) = softmax(QK^T / sqrt(d_k)) * V
This is the mathematical foundation of how the LLM processes information.
Understanding this helps understand what the cognitive loop is actually computing.

## Causal Mathematics (Pearl 2009)

### The Causal Hierarchy
Level 1 Association: P(Y|X) — observational
Level 2 Intervention: P(Y|do(X)) — interventional
Level 3 Counterfactual: P(Y_x=x | X=x', Y=y') — counterfactual

### Do-Calculus
The do operator represents intervention — setting a variable to a value.
P(Y|do(X=x)) ≠ P(Y|X=x) unless all confounders are controlled.
The backdoor adjustment formula:
P(Y|do(X)) = sum_z P(Y|X,Z=z) * P(Z=z)

IMPLEMENTATION:
DoWhy library implements this mathematically.
Never use P(Y|X) when P(Y|do(X)) is needed — this is the core distinction.
Structural causal model = directed acyclic graph (DAG) + structural equations.

### Structural Causal Models
Each node = variable. Each directed edge = causal relationship.
Structural equation: Y = f(parents(Y), noise_Y)
Interventions: remove incoming edges to X, set X=x.
Counterfactuals: compute what Y would have been under different X.

## Graph Theory — Knowledge Graph Structure

### Graph Properties
Degree centrality: how many connections a node has — importance measure.
Betweenness centrality: how often a node is on shortest paths — bridge measure.
Clustering coefficient: how connected a node's neighbors are — cohesion measure.

IMPLEMENTATION:
High betweenness = bridge concepts connecting knowledge domains.
Low clustering in a domain = sparse knowledge needing development.
Knowledge graph health metric = average clustering coefficient.

### Path Algorithms
Shortest path: minimum hops between two concepts.
Used for: how are these two concepts connected?
BFS/DFS: exploring concept neighborhoods.

## Optimization Theory

### Gradient Descent
The mathematical foundation of neural network learning.
Update rule: θ = θ - η * ∇L(θ)
η = learning rate. ∇L = gradient of loss.

### EWC Loss (Kirkpatrick et al. 2017)
L_EWC = L_new + (λ/2) * Σ_i F_i * (θ_i - θ*_i)^2
F_i = Fisher information for parameter i.
θ*_i = optimal parameter value for previous task.
λ = 5000 (empirically found to work well).

IMPLEMENTATION:
This is the exact loss function for ewc_learner.py.
Fisher information = expected squared gradient = importance of each weight.

## Calibration Mathematics (Guo et al. 2017)

### Expected Calibration Error
ECE = Σ_m (|B_m|/n) * |acc(B_m) - conf(B_m)|
Group predictions into confidence bins B_m.
For each bin: measure |average_accuracy - average_confidence|.
Weight by bin size. Sum.

### Temperature Scaling
Calibrated_logits = logits / T
T = single learned parameter > 1 typically.
Minimizes negative log likelihood on validation set.

IMPLEMENTATION:
confidence_tracker.py implements temperature scaling.
ECE measurement after every 100 predictions.
Alert if ECE exceeds 0.10.

## Key Mathematicians and Their Contributions
- Shannon (1948): Information theory — entropy, mutual information
- Bayes (1763): Probability updating with evidence
- Pearl (2009): Causal calculus — do-operator, DAGs
- Kirkpatrick et al. (2017): EWC — Fisher information for continual learning
- Guo et al. (2017): Temperature scaling — ECE calibration metric
- Hochreiter and Schmidhuber (1997): LSTM — long short-term memory
- Vaswani et al. (2017): Attention is all you need — transformer architecture
