---
name: virtual-agi-multidisciplinary
description: Use this skill before any significant implementation decision — designing components, choosing algorithms, evaluating approaches, or when any decision affects how the system learns, remembers, reasons, or forms goals. Ensures every decision satisfies all ten knowledge domains simultaneously.
---

# Virtual AGI Multidisciplinary Framework

## The Principle
Every implementation decision must satisfy all ten fields simultaneously. Nine satisfied and one violated = incorrect implementation.

## Quick Check Before Every Decision
```
NEUROSCIENCE:      timing + emotional weighting + reconstruction
COGNITIVE PSYCH:   capacity limits + schema integration + spacing effect
COMPUTER SCIENCE:  complexity + encapsulation + fault tolerance
PHILOSOPHY MIND:   intentionality + genuine vs simulated + identity
MATHEMATICS:       probabilities + do-calculus + calibration
PHYSICS:           information cost + entropy + noise robustness
LINGUISTICS:       pragmatics + context + grounding
DEV BIOLOGY:       prerequisites + simplicity + experience-shaping
CONSCIOUSNESS:     global workspace + higher-order + honesty
ENGINEERING:       simplest + observable + reversible + documented
```

## What Each Field Demands — Implementation Level

### Neuroscience
- Memory encodes rapidly (hippocampal speed) — not batch processed
- Consolidation happens during rest/idle — not during active processing
- Emotional significance multiplies memory encoding strength
- Retrieval is reconstructive — builds memory from components, not playback
- Attention filters actively — not passive accumulation
- Working memory capacity = 7 ± 2 (hard limit from Miller 1956)

### Cognitive Psychology
- New knowledge attaches to existing schemas — never stored in isolation
- Spacing effect: distributed consolidation > massed consolidation
- Dual process: fast automatic (System 1) + slow deliberate (System 2)
- Cognitive load has real limits — exceeding them causes failure
- Transfer-appropriate processing: retrieval context should match encoding context
- Generation effect: self-generated knowledge retained better than received knowledge

### Computer Science
- Every operation has known time complexity — O(n log n) or better for common operations
- Concurrent operations are race-condition free
- Components are independently testable — no hidden dependencies
- All failures degrade gracefully — no catastrophic collapse
- State writes are atomic — partial writes never leave corrupt state
- Version control: every working state committed before changes

### Philosophy of Mind
- Intentionality: knowledge must genuinely refer to things, not just symbols pointing to symbols
- Chinese Room distinction: producing correct outputs ≠ understanding
- Personal identity: what makes the system the same system across time must be coherent
- Frame problem: the system must know what is relevant in any given situation
- Functionalism: mental states defined by functional roles — what they do, not what they are made of

### Mathematics
- Confidence scores follow probability axioms and Bayes theorem
- P(Y|X) ≠ P(Y|do(X)) — correlation is not causation — always distinguish these
- Fisher information identifies which weights matter for existing knowledge (EWC)
- Expected Calibration Error measures difference between confidence and accuracy
- Knowledge graph embeddings (TransE, RotatE) allow incomplete graph reasoning

### Physics
- Landauer's principle: erasing information costs energy — memory is not free
- Entropy: knowledge base without active curation naturally becomes disordered
- Information is physical and measurable — track knowledge base information content
- Every measurement contains noise — design for robustness not perfect signal
- Thermodynamic limits on computation exist — design for efficiency

### Linguistics
- Pragmatics (what is meant) ≠ semantics (what is said) — handle both
- Context dependency: meaning of almost every utterance depends on context
- Grounding problem: words get meaning from connection to what they refer to — not from other words
- Compositionality: meaning of whole is built from meaning of parts + structure
- Presupposition: language communicates more than it explicitly states

### Developmental Biology
- Build order respects developmental dependencies — memory before reasoning
- Each developmental stage scaffolds the next — cannot skip stages
- Experience-dependent plasticity: system must be genuinely shaped by experience
- Critical periods: early learning has disproportionate influence on final architecture
- Progressive differentiation: start general, develop specializations through use

### Consciousness Research
- Global Workspace Theory (Baars 1988): integration layer must broadcast to all components
- Higher Order Theories: self model must represent own cognitive states genuinely
- Access consciousness (information available for reasoning) is more tractable than phenomenal consciousness
- Attention Schema Theory (Graziano): system should model its own attention processes
- Integrated Information: design for integration — not just modularity

### Engineering Implementation
- Build simplest correct implementation first — then extend
- Every component must emit observable metrics
- Every change is reversible — commit working state before changing
- Document why every decision was made — not just what was done
- Technical debt in cognitive architecture compounds — pay it immediately
- Systems thinking: whole behavior cannot be predicted from parts alone

## Research Grounding For This Framework
- Neuroscience: Ebbinghaus (1885), Damasio (1994), Squire (1992)
- Cognitive Psych: Miller (1956), Baddeley (1974), Guo et al. (2017)
- Computer Science: Knuth, standard complexity theory
- Philosophy: Searle (1980), Chalmers (1996), Pearl (2009)
- Mathematics: Shannon (1948), Pearl (2009), Kirkpatrick et al. (2017)
- Physics: Landauer (1961), Shannon (1948)
- Linguistics: Grice (1975), Frege (1892), Lakoff (1980)
- Dev Biology: Piaget (1952), Waddington (1957)
- Consciousness: Baars (1988), Dehaene (2003), Graziano (2013)
- Engineering: DeepMind HOPE (2025), Parisi et al. (2019)
