# Cognitive Psychology — Core Knowledge for Virtual AGI

## Schema Theory (Bartlett 1932, Piaget 1952)

### What Schemas Are
Mental frameworks that organize knowledge and guide understanding.
New information is interpreted in terms of existing schemas.
Without schemas, new knowledge has no structure to attach to — it is isolated and quickly lost.
Schemas are not static — they update when new information conflicts with existing structure.

Two processes of schema change:
- Assimilation: fitting new information into existing schema
- Accommodation: modifying existing schema to fit new information

IMPLEMENTATION: Every new concept must search for existing schemas to attach to.
If no schema found with similarity > 0.5, create new schema.
If schema found, integrate new concept as schema member.
Knowledge graph schema_id edges track which schema each concept belongs to.

## Working Memory Model (Baddeley and Hitch 1974)

### Components
Four components all operating simultaneously:
1. Central Executive: attentional control, task coordination, inhibition
2. Phonological Loop: verbal rehearsal (speech-based storage)
3. Visuospatial Sketchpad: visual and spatial information
4. Episodic Buffer: integrates information, connects to long-term memory

### Capacity and Chunking
Raw capacity: 4 items (Cowan 2001 revision) to 7 items (Miller 1956).
Chunking dramatically increases effective capacity.
Expert chess players chunk board positions into meaningful patterns — perceiving fewer larger units.

IMPLEMENTATION: Working memory item = one chunk not one token.
The system must learn to chunk — grouping related concepts into single working memory items.
Chunking emerges naturally from semantic memory organization.

## Spacing Effect and Distributed Practice (Ebbinghaus 1885, Cepeda 2006)

### The Phenomenon
Spaced practice produces far better retention than massed practice.
Studying the same total time but distributed across sessions beats studying all at once.
The optimal spacing interval increases as learning progresses.

### Expanding Retrieval Practice
Practice retrieving information (testing effect) strengthens memory more than re-reading.
Retrieval itself is a powerful memory modifier.

IMPLEMENTATION: Consolidation schedule must implement spaced repetition.
Items reviewed at expanding intervals: 1 day, 3 days, 1 week, 2 weeks, 1 month.
Each successful retrieval expands the next interval.
stability = stability * (1 + 0.5 * retrievals)  # Grows with each retrieval

## Dual Process Theory (Kahneman 2011, Evans 2003)

### System 1 and System 2
System 1: Fast, automatic, intuitive, parallel, associative.
System 2: Slow, deliberate, controlled, sequential, rule-based.
Most cognition is System 1. System 2 activates for novel or difficult problems.

### Cognitive Ease and Cognitive Strain
Cognitive ease (fluency) → System 1. Things feel true when processing is easy.
Cognitive strain → System 2. Effort activates careful analysis.

IMPLEMENTATION: Virtual AGI needs both modes.
Fast path: pattern retrieval from procedural memory for familiar situations.
Slow path: deliberate causal reasoning for novel or high-stakes situations.
Switching between modes based on familiarity and confidence.

## Transfer of Learning (Thorndike and Woodworth 1901)

### Identical Elements Theory
Transfer occurs to the extent that situations share identical elements.
More common elements = more transfer.
This led to the modern understanding of feature-based transfer.

### Near vs Far Transfer
Near transfer: applying learning to very similar situations.
Far transfer: applying learning to very different situations.
Far transfer requires abstract representation — not just surface features.

IMPLEMENTATION: Transfer engine must extract abstract principles from specific experiences.
Surface features in episodic memory. Abstract principles in semantic memory.
Transfer succeeds when abstract principle detected in new surface context.

## Metacognition (Flavell 1979, Nelson and Narens 1990)

### What Metacognition Is
Thinking about one's own thinking.
Monitoring: awareness of current cognitive state.
Control: adjusting cognitive processes based on monitoring.

### Calibration
Well-calibrated person: 80% confidence → correct 80% of the time.
Most people are overconfident — stated confidence exceeds actual accuracy.
Experts in a domain are better calibrated within that domain.

IMPLEMENTATION: Self model engine implements metacognitive monitoring.
Confidence calibration tracks stated vs actual accuracy.
ECE (Expected Calibration Error) measures calibration quality.
Target: ECE < 0.05 (Guo et al. 2017).

### Dunning-Kruger Effect
People with limited knowledge overestimate their competence.
People with extensive knowledge underestimate their competence.
Both directions of miscalibration are real.

IMPLEMENTATION: Confidence calibration must track domain-specific accuracy.
New domains: apply uncertainty bonus. Familiar domains: apply accuracy from history.

## Cognitive Load Theory (Sweller 1988)

### Types of Cognitive Load
Intrinsic load: complexity inherent in the material.
Extraneous load: complexity from poor presentation or organization.
Germane load: cognitive effort directed toward learning.

### Working Memory Limitation as Design Constraint
When cognitive load exceeds working memory capacity, learning fails.
The system must manage cognitive load actively.

IMPLEMENTATION: Working memory must evict low-priority items when capacity reached.
Priority = importance * recency * relevance_to_current_goal.
High cognitive load situations: simplify processing, defer non-essential tasks.

## Key Researchers
- Bartlett (1932): Schema theory — memory is reconstructive
- Miller (1956): Magic number 7 — working memory capacity
- Baddeley and Hitch (1974): Multi-component working memory model
- Ebbinghaus (1885): Forgetting curve and spacing effect
- Flavell (1979): Metacognition defined
- Sweller (1988): Cognitive load theory
- Kahneman (2011): Dual process theory — Thinking Fast and Slow
- Guo et al. (2017): Confidence calibration in neural networks
