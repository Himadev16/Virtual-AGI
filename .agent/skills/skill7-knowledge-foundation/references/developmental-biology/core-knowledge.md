# Developmental Biology — Core Knowledge for Virtual AGI

## Piaget's Cognitive Development (1952)

### Four Stages of Development
1. Sensorimotor (0-2 years): learning through physical interaction with world
2. Preoperational (2-7 years): symbolic thinking, language acquisition, egocentrism
3. Concrete Operational (7-11 years): logical thinking about concrete objects
4. Formal Operational (12+): abstract reasoning, hypothetical thinking

### Key Insight: Stages Cannot Be Skipped
Each stage provides the cognitive foundation for the next.
You cannot develop formal operational thinking without first developing concrete operational thinking.
Development is sequential and each stage is prerequisite to the next.

IMPLEMENTATION:
The Virtual AGI build order respects this principle.
Memory system (sensorimotor analog) must exist before reasoning engine (formal operations analog).
Learning engine must work before causal reasoning can develop.
Components that depend on others cannot be built first.

### Schema Development
Children develop schemas through assimilation and accommodation.
Disequilibrium (when new information does not fit existing schemas) drives development.
Equilibration: the process of restoring balance by updating schemas.

IMPLEMENTATION:
When new information contradicts existing knowledge:
- Try assimilation first (fit new into existing schema)
- If fails, trigger accommodation (update schema)
- Log the disequilibrium event — it indicates important learning
Contradiction detection process implements cognitive disequilibrium detection.

## Critical Periods (Lorenz 1935, Hubel and Wiesel 1962)

### What Critical Periods Are
Windows of heightened neural plasticity during which specific learning occurs optimally.
Imprinting in birds: Lorenz showed goslings imprint on first moving object in critical period.
Visual cortex: depriving kittens of visual input during critical period → permanent deficits.
Language: children acquire languages more easily and with better outcomes before puberty.

### Why Critical Periods Exist
Initial state of high plasticity allows rapid learning.
Plasticity then decreases to stabilize what was learned.
Trade-off: early flexibility vs later stability.

IMPLEMENTATION:
Virtual AGI should have high learning rates for new domains initially.
As domain knowledge accumulates, reduce plasticity for that domain.
EWC lambda increases with accumulated knowledge in a domain.
Permanent memory module represents post-critical-period consolidated knowledge.

## Epigenesis and Gene-Environment Interaction (Waddington 1957)

### Epigenesis
Development is not the simple unfolding of a genetic program.
Environment actively shapes developmental outcomes.
The same genotype can produce very different phenotypes in different environments.

### Canalization
Waddington's epigenetic landscape: development follows preferred channels (canals).
Normal development is buffered against perturbations.
But under extreme conditions, development can switch to alternative pathways.

IMPLEMENTATION:
Virtual AGI must be genuinely shaped by its environment of experiences.
The same initial architecture + different experiences = different cognitive outcomes.
This is not a bug — it is what makes the system an agent not just a tool.
Different environments should produce different but coherent cognitive profiles.

## Vygotsky's Zone of Proximal Development (1978)

### What ZPD Is
The distance between what a learner can do independently and what they can do with guidance.
Learning is most effective in the ZPD — tasks slightly beyond current ability.
Too easy: no learning. Too hard: frustration, no learning.

### Scaffolding
Temporary support provided to enable learning in the ZPD.
Good scaffolding is gradually removed as the learner develops competence.

IMPLEMENTATION:
Learning difficulty should be calibrated to current capability.
Too-familiar experiences: low learning value. Novel but connected experiences: high learning value.
Learning velocity metric: if velocity is too low, seek harder challenges.
If velocity is too low for extended period, the system needs new types of experience.

## Experience-Dependent Plasticity (Greenough 1972)

### Experience-Expectant Plasticity
Evolved to use information that reliably occurs in all normal environments.
Visual system: expects light input during development.
Language system: expects linguistic input during critical period.

### Experience-Dependent Plasticity
Specialized modifications in response to unique individual experiences.
This is the mechanism underlying individual differences in cognitive development.
Memory formation and skill acquisition are both experience-dependent.

IMPLEMENTATION:
Virtual AGI should develop differently based on its unique experience history.
Systems experiencing more causal reasoning tasks should develop stronger reasoning.
Systems experiencing more language tasks should develop richer linguistic representations.
This individuation is a feature — it means the system is genuinely learning.

## Developmental Cascades (Masten 2001)

### What Cascades Are
Early developmental outcomes affect later outcomes — cascading effects.
Secure attachment → better emotional regulation → better learning → better outcomes.
Early deficits compound over time. Early advantages also compound.

IMPLEMENTATION:
Early phase failures in Virtual AGI will cascade through later phases.
Getting memory system right is more important than getting it fast.
A weak memory foundation makes learning engine unreliable which makes reasoning unreliable.
This is why the build order must be respected and each component properly completed.

## Key Developmental Biologists and Contributions
- Piaget (1952): Stages of cognitive development — assimilation and accommodation
- Vygotsky (1978): Zone of Proximal Development — scaffolded learning
- Lorenz (1935): Critical periods — imprinting in birds
- Hubel and Wiesel (1962): Critical period in visual cortex
- Waddington (1957): Epigenetic landscape — canalization
- Greenough (1972): Experience-dependent plasticity
- Masten (2001): Developmental cascades — early effects compound
