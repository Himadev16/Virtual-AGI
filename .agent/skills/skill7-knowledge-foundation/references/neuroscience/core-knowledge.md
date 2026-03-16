# Neuroscience — Core Knowledge for Virtual AGI

## Memory Systems (Squire 1992, Tulving 1985)

### Hippocampal System — Episodic Memory
The hippocampus rapidly encodes new experiences in a single exposure.
It binds together the elements of an experience — what, where, when, emotional context.
Critically: hippocampal encoding is fast but fragile. Without consolidation it decays.
Consolidation moves memories to neocortex over hours to years during sleep and rest.

IMPLEMENTATION: Episodic memory must encode immediately (not batch). Must store full context — not just content. Must run consolidation during idle periods not during active processing.

### Neocortical System — Semantic Memory
Semantic knowledge lives in the neocortex and builds up slowly through repeated exposure.
It is extracted from episodic memories through a process of generalization.
Pattern completion: partial cues retrieve full memories.
Pattern separation: similar experiences are stored distinctly to prevent confusion.

IMPLEMENTATION: Semantic memory builds from episodic memory through consolidation. Knowledge graph represents the neocortical semantic network. New concepts extracted from repeated episodic patterns.

### Prefrontal Cortex — Working Memory (Baddeley 1974)
Working memory is not a single store but a multi-component system:
- Phonological loop: verbal and auditory information
- Visuospatial sketchpad: visual and spatial information
- Central executive: attentional controller
- Episodic buffer: integrates information across systems

CAPACITY: 7 ± 2 chunks (Miller 1956). This is a fundamental limit, not a design choice.
DURATION: Without rehearsal, working memory decays in 15-30 seconds.

IMPLEMENTATION: Working memory = Redis with capacity 7, TTL 30 minutes. Central executive = attention_controller.py.

### Procedural Memory — Basal Ganglia
Skills and habits are stored in the basal ganglia and cerebellum.
Procedural memory is implicit — operates without conscious access.
Strengthens through repetition — specifically through successful execution.

IMPLEMENTATION: Procedural memory stores successful strategy patterns. Retrieves automatically when similar situation detected. Does not require conscious invocation.

## Memory Consolidation (Stickgold 2005)

### Systems Consolidation
Initial rapid encoding in hippocampus. Slow transfer to neocortex over weeks/months.
Sleep plays critical role — memory replay occurs during slow-wave sleep.
The hippocampus replays recent experiences, training the neocortex.

IMPLEMENTATION: Consolidation process runs during idle periods (mimicking sleep). Fast-to-slow memory module transfer in learning engine. Important memories strengthened, trivial ones faded.

### Synaptic Consolidation
At the cellular level, long-term potentiation (LTP) strengthens synaptic connections.
The equation: neurons that fire together wire together (Hebb 1949).
Requires protein synthesis — takes hours. This is why memories need time to consolidate.

IMPLEMENTATION: Ebbinghaus forgetting curve models this decay mathematically.
retention = e^(-time/stability). Stability doubles on each successful retrieval.

## Attention Systems (Posner 1980)

### Selective Attention
The brain does not process all sensory input equally.
Top-down attention: goal-directed, controlled by frontal cortex.
Bottom-up attention: stimulus-driven, driven by salience (novelty, intensity, contrast).

IMPLEMENTATION: Sensory buffer implements both top-down (goal-alignment scoring) and bottom-up (novelty + intensity scoring) attention. Importance = 0.4*(goal_relevance) + 0.3*(novelty) + 0.3*(intensity).

### Attentional Spotlight
Attention selects approximately 3-4 items for deep processing at any moment.
Unattended stimuli are processed to some degree but not encoded as strongly.

IMPLEMENTATION: Working memory capacity relates directly to attentional capacity. Items in working memory are receiving attentional processing.

## Emotional Memory (Damasio 1994, LeDoux 1996)

### Somatic Marker Hypothesis (Damasio)
Emotional responses to outcomes — somatic markers — guide decision-making.
Patients with damage to vmPFC lose ability to make good decisions despite intact reasoning.
Emotions are not opposed to rational decision-making. They are required for it.
Emotional tagging of experiences tells the system what matters.

IMPLEMENTATION: Every experience receives valence score. Strong valence = stronger memory encoding. Valence influences goal priority. Without this tagging, all experiences are computationally equivalent.

### Amygdala — Emotional Learning
Amygdala modulates memory consolidation in the hippocampus.
High emotional arousal → stronger memory formation.
Fear conditioning: single-trial learning of threatening stimuli.

IMPLEMENTATION: Emotional intensity multiplies memory encoding strength.
encoding_strength = base_strength * (1 + abs(valence) * 2.0)

## Neuroplasticity

### Hebbian Plasticity
"Neurons that fire together wire together" (Hebb 1949).
Co-activation of neurons strengthens their connection.
This is the cellular basis of associative learning.

IMPLEMENTATION: Knowledge graph edge strength increases with co-activation.
When concepts appear together repeatedly, SIMILAR_TO edge strength increases.

### Synaptic Plasticity — LTP and LTD
Long-term potentiation (LTP): repeated stimulation strengthens synapses.
Long-term depression (LTD): low-frequency stimulation weakens synapses.
This bidirectional plasticity allows both learning and forgetting.

IMPLEMENTATION: Memory strength increases on retrieval (LTP analog). Memories below retention threshold are weakened (LTD analog). Both strengthening and weakening are required.

## Key Researchers and Their Contributions
- Hebb (1949): Hebbian learning — neurons that fire together wire together
- Miller (1956): 7 ± 2 working memory capacity
- Tulving (1972, 1985): Episodic vs semantic memory distinction
- Squire (1992): Declarative vs non-declarative memory taxonomy
- Baddeley (1974): Working memory multi-component model
- Damasio (1994): Somatic marker hypothesis — emotion in cognition
- LeDoux (1996): Amygdala in emotional memory
- Stickgold (2005): Sleep and memory consolidation
- Ebbinghaus (1885): Forgetting curve — retention = e^(-t/S)
