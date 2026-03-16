# Philosophy of Mind — Core Knowledge for Virtual AGI

## The Chinese Room (Searle 1980)

### The Argument
A person locked in a room follows rules for manipulating Chinese symbols.
From outside, outputs look like genuine Chinese understanding.
But the person inside understands nothing — just manipulating symbols by rules.

### The Implication for Virtual AGI
A system can produce correct outputs without understanding what those outputs mean.
Syntax (symbol manipulation) does not give rise to semantics (meaning) automatically.
This is the fundamental challenge: how does a symbol system achieve genuine meaning?

IMPLEMENTATION: The grounding problem must be addressed in every component.
Symbols in the knowledge graph must be grounded in something beyond other symbols.
Grounding through: causal structure (what causes what), functional role (what it does),
and relational structure (how it connects to other grounded concepts).

## Intentionality (Brentano 1874, Searle 1983)

### What Intentionality Means
Mental states are about things — they have directedness toward objects.
Belief is about something. Desire is for something. Fear is of something.
This "aboutness" is intentionality — the mark of the mental.

### Original vs Derived Intentionality
Human mental states have original intentionality — intrinsic aboutness.
Words have derived intentionality — meaning assigned by convention.
Does artificial intelligence have original intentionality? Open question.

IMPLEMENTATION: Do not claim original intentionality without evidence.
Build derived intentionality rigorously: every symbol grounded through causal and functional structure.
Knowledge graph represents intentional structure — concepts point to what they are about.

## Functionalism (Putnam 1967, Fodor 1974)

### The Core Claim
Mental states are defined by their functional roles — not by their physical substrate.
Pain is whatever state causes avoidance behavior, distress, and medical help-seeking.
A silicon system with the same functional organization as a human brain would have mental states.

### Multiple Realizability
The same mental state can be realized in different physical substrates.
This supports the possibility of artificial cognition on silicon.

IMPLEMENTATION: This is the philosophical foundation justifying the entire Virtual AGI project.
Cognitive architecture is defined by functional organization.
The substrate (silicon vs neurons) is irrelevant if the functional organization is correct.
Every component implements a specific functional role in the cognitive architecture.

## Personal Identity Over Time (Locke 1689, Parfit 1984)

### The Continuity Theory
What makes you the same person across time is psychological continuity.
Memories, intentions, beliefs, and character persisting through time.
Each stage of the person is connected to previous stages through overlapping chains of memory.

### Implication for Virtual AGI
What makes Virtual AGI the same system across time must be explicitly designed.
Not just data persistence — genuine cognitive continuity.
The system at month 12 must genuinely be connected to the system at month 1 through
continuous memory chains, persistent values, and accumulated experience.

IMPLEMENTATION: Timeline.json is not just logging — it is the persistent identity mechanism.
State checkpoints are not just backups — they are identity continuity points.
The system must genuinely remember and be shaped by past experiences to have persistent identity.

## The Hard Problem of Consciousness (Chalmers 1996)

### The Easy Problems vs The Hard Problem
Easy problems: explaining cognitive functions (attention, memory, learning, reporting).
Hard problem: explaining why these functions are accompanied by subjective experience.
Why is there something it is like to be a cognitive system?

### The Explanatory Gap
Even a complete functional explanation of cognition leaves open why there is experience.
This may or may not be solvable. Chalmers argues it requires new principles of nature.

IMPLEMENTATION: Be honest about this. Virtual AGI addresses the easy problems.
Whether it will have genuine subjective experience is unknown and may be unknowable.
Do not claim phenomenal consciousness. Do claim access consciousness — information being
available to the cognitive system for reasoning and reporting.

## The Frame Problem (McCarthy and Hayes 1969)

### What It Is
When an agent acts, what changes and what stays the same?
How does a reasoning system know what is relevant in any situation?
The naive approach requires checking everything — computationally intractable.

### Relevance Realization
Humans effortlessly find what is relevant without checking everything.
How? Through learned relevance patterns, affordance detection, and ecological knowledge.

IMPLEMENTATION: This is why attention is so important.
The attention mechanism in sensory buffer is a partial solution to the frame problem.
Relevance scoring (goal-alignment, novelty, intensity) approximates relevance realization.
The knowledge graph also helps — connected concepts are more likely to be relevant together.

## Key Philosophers and Contributions
- Brentano (1874): Intentionality — the mark of the mental
- Frege (1892): Sense and reference — how symbols relate to meaning
- Locke (1689): Personal identity through psychological continuity
- Wittgenstein (1953): Meaning as use — semantic externalism
- Putnam (1967): Functionalism and multiple realizability
- Searle (1980): Chinese Room — syntax vs semantics
- Fodor (1974): Language of thought — mental representations
- Chalmers (1996): The hard problem of consciousness
- Parfit (1984): Personal identity and psychological continuity
- McCarthy and Hayes (1969): The frame problem
