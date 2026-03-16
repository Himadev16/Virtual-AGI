# Physics — Core Knowledge for Virtual AGI

## Information as Physical (Landauer 1961, Wheeler 1990)

### Landauer's Principle
Erasing one bit of information requires minimum energy: kT * ln(2) joules.
k = Boltzmann constant, T = temperature.
At room temperature: ~2.85 × 10^-21 joules per bit erased.
Memory is not free. Forgetting has a physical cost.

IMPLEMENTATION:
Memory pruning is not neutral — it has a cost (information lost forever).
Be selective about what gets pruned. High-importance memories never pruned.
The Ebbinghaus decay curve models which memories to prune.

### Wheeler's It From Bit
John Wheeler proposed that physical reality is fundamentally informational.
"Every particle, every field of force, even the space-time continuum itself —
derives its function, its meaning, its very existence from binary choices."
Information is not just a human concept — it is physically fundamental.

IMPLEMENTATION:
The knowledge base contains real information in the Shannon sense.
Information content = -log2(probability).
Surprising facts have high information content. Common knowledge has low content.
Track information density per domain to measure knowledge development.

## Thermodynamics and Entropy

### Second Law of Thermodynamics
Entropy of a closed system tends to increase.
Order becomes disorder without active maintenance.
Applied to knowledge: an unorganized knowledge base will become incoherent without active curation.

### Entropy and Knowledge
A knowledge base without consolidation accumulates contradictions and loses structure.
Active consolidation is what maintains cognitive order against entropy.
This is why the consolidation process is essential — not optional.

IMPLEMENTATION:
Coherence score measures cognitive entropy.
Score below 0.6 = entropy accumulating faster than consolidation manages.
Contradiction detection process actively reduces cognitive entropy.
Knowledge graph pruning removes low-confidence edges that add noise.

### Maxwell's Demon
A thought experiment: a demon sorts molecules, decreasing entropy.
But the demon must remember which molecules it sorted — information storage increases entropy elsewhere.
Total entropy still increases. You cannot cheat thermodynamics.

IMPLEMENTATION:
Memory consolidation seems to reduce entropy (organizing knowledge).
But the process itself requires computational resources — energy — which increases total entropy.
Design consolidation to be energetically efficient — only process memories that need it.

## Signal Processing — Noise and Information

### Signal-to-Noise Ratio
Real-world inputs always contain noise.
SNR = signal_power / noise_power
High SNR = clear signal. Low SNR = noisy, unreliable.

IMPLEMENTATION:
Every sensory input has noise — the importance score must account for this.
Low-importance signals may be noise masquerading as signal.
Threshold 0.3 represents a noise floor — below this, unreliable.

### Nyquist Theorem
To accurately capture a signal, sample at least 2x the highest frequency.
For cognitive systems: to accurately track rapidly changing situations,
the cognitive loop must run faster than the rate of situation change.

IMPLEMENTATION:
Cognitive loop cycle time must be short enough to track relevant changes.
Fast loop = more responsive but more resource intensive.
Balance: 5 second target cycle for standard interactions.

## Quantum Considerations (Penrose 1989, Tegmark 2000)

### Penrose-Hameroff Hypothesis
Roger Penrose proposed consciousness depends on quantum effects in microtubules.
This remains highly controversial — most neuroscientists reject it.
But it raises the question: does cognition require quantum effects?

### Tegmark's Refutation
Max Tegmark calculated that quantum coherence in neurons decoheres in ~10^-13 seconds.
Too fast to influence neural processes which operate at millisecond timescales.
Current consensus: brain computation is classical, not quantum.

IMPLEMENTATION:
Virtual AGI can be implemented on classical silicon — quantum hardware not required.
The physical substrate does not need to be quantum for cognitive architecture to work.
This supports the feasibility of the entire project.

## Complexity Theory

### Computational Complexity Classes
P: problems solvable in polynomial time.
NP: problems verifiable in polynomial time.
PSPACE: problems solvable with polynomial space.

### Implications for AGI
Some cognitive tasks may be computationally hard in the formal sense.
Planning in complex environments can be PSPACE-complete.
This is why approximate methods and heuristics are essential — exact solutions may be intractable.

IMPLEMENTATION:
Causal reasoning and planning: use approximate inference not exact.
DoWhy uses approximate methods for complex causal graphs.
Working memory limit = 7 is also a complexity management strategy.
Limiting active items reduces the combinatorial explosion of reasoning.

## Physical Limits on Computation (Bremermann 1962)

### Bremermann's Limit
Maximum processing rate of a physical system:
~10^47 bits per second per gram of matter.
A 1 kg computer: ~10^50 operations per second maximum.
Human brain: ~10^26 operations per second (estimated).

IMPLEMENTATION:
Current hardware is far from these limits.
But this means there is enormous room for improvement in computational efficiency.
Virtual AGI running on current hardware has perhaps 10^15 operations per second.
The gap between current hardware and physical limits is approximately 35 orders of magnitude.

## Key Physicists and Contributions
- Landauer (1961): Physical cost of information erasure
- Shannon (1948): Information entropy — mathematical and physical
- Wheeler (1990): It from bit — information as fundamental
- Boltzmann (1877): Statistical mechanics — entropy at microscopic level
- Nyquist (1928): Sampling theorem — signal processing foundation
- Penrose (1989): Quantum mind hypothesis
- Tegmark (2000): Refutation of quantum mind — classical computation sufficient
- Bremermann (1962): Physical limits on computation speed
