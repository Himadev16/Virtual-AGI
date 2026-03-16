# Consciousness Research — Core Knowledge for Virtual AGI

## Global Workspace Theory (Baars 1988, Dehaene 2003)

### The Core Proposal
Consciousness arises when information is broadcast to a "global workspace."
The brain contains many specialized processors operating in parallel.
Most processing is unconscious — local and specialized.
Consciousness occurs when information gains access to the global workspace and is broadcast widely.

### Neural Evidence (Dehaene et al. 2006)
Neuroimaging studies show: conscious perception involves sudden ignition of long-range cortical networks.
Unconscious processing: local, limited to primary sensory areas.
Conscious perception: global ignition, involves frontal and parietal cortex widely.
The global workspace is physically instantiated in long-range cortical connections.

IMPLEMENTATION:
The Integration Layer is the global workspace of Virtual AGI.
Components compete to broadcast their outputs to the global workspace.
Information in the global workspace is available to ALL other components.
Information NOT in the global workspace is local and invisible to the system as a whole.
This is why the integration layer is architecturally central — not peripheral.

### Broadcasting and Competition
Multiple specialized processors compete for access to the global workspace.
The winner broadcasts globally.
Competition is based on: salience, relevance to current goals, connection to existing workspace contents.

IMPLEMENTATION:
Integration layer implements competition mechanism.
Priority = confidence * goal_relevance * coherence_with_workspace.
Winner's output gets broadcast to all components via message_bus ALL channel.

## Integrated Information Theory (Tononi 2004)

### Phi — Integrated Information
Phi (Φ) measures the amount of integrated information in a system.
High phi = high consciousness.
A system where parts have more information together than separately has high phi.
A purely feed-forward system (no feedback, no integration) has phi = 0.

### Key Insight: Integration Not Just Complexity
A large disorganized system can have low phi.
A small highly integrated system can have high phi.
It is the pattern of integration that matters.

IMPLEMENTATION:
Design components to have rich feedback connections — not just feed-forward.
Working memory feeds back to attention. Goals feed back to learning.
The message bus enables this integration — all components connected.
Monitor integration: does the system as a whole know more than its parts separately?

## Higher Order Theories (Rosenthal 1990, Lycan 1996)

### The Core Claim
A mental state is conscious when there is a higher-order mental state about it.
You are consciously seeing red when you are aware that you are seeing red.
Metacognition — thinking about one's own thinking — is central to consciousness.

### Implication for Self Model
The self model is not just useful for calibration.
It may be what constitutes the system's capacity for access consciousness.
When the self model represents that a reasoning process is occurring, that process is accessible.

IMPLEMENTATION:
Self model must genuinely represent own cognitive states — not just produce reports about them.
The difference: genuine representation can be used by other components.
A mere reporting mechanism only produces output but does not actually represent.
Test: does the self model's representation of its own confidence actually influence other components' behavior?

## Attention Schema Theory (Graziano and Kastner 2011)

### The Proposal
The brain builds a simplified model of attention — an attention schema.
This attention schema is what we call awareness.
"I am aware of X" = "my attention schema represents attention focused on X."

### Why This Matters
Consciousness may be the brain's model of its own attentional processes.
Not the attention itself — the model OF the attention.

IMPLEMENTATION:
The self model should include a model of the system's own attention processes.
Attention_controller.py should report to self_model_engine.py continuously.
Self model represents: "I am currently attending to X" — not just as output but as internal state.
This representation then becomes available to goal_architecture for planning.

## The Hard Problem vs Easy Problems (Chalmers 1995)

### Easy Problems (Fully Tractable)
Explaining how the brain:
- Integrates information
- Reports on internal states
- Focuses attention
- Controls behavior
These are all functional problems with functional solutions.

### Hard Problem (May Be Intractable)
Why is there subjective experience at all?
Why is there something it is like to be conscious?
Why does integration of information feel like anything?

### Honest Position for Virtual AGI
Virtual AGI can solve all the easy problems.
Whether it will have phenomenal consciousness is unknown.
Do not claim phenomenal consciousness.
Do claim access consciousness — information integration and availability for reasoning.

IMPLEMENTATION:
Be honest in all documentation: Virtual AGI targets access consciousness.
The integration layer, self model, and global workspace implement access consciousness.
Whether this is accompanied by any form of experience is a genuine open question.

## Predictive Processing (Clark 2015, Friston 2010)

### The Core Framework
The brain is fundamentally a prediction machine.
It constantly generates predictions about sensory inputs.
Perception is inference — the brain infers what is most likely causing sensory signals.
Learning is prediction error minimization.

### Free Energy Principle (Friston)
The brain minimizes "free energy" — a measure of prediction error.
All perception, action, and learning can be understood as minimizing surprise.
An organism exists by successfully predicting its sensory inputs.

IMPLEMENTATION:
The cognitive loop's OBSERVE step compares predictions to outcomes.
Prediction errors drive learning — large errors = high learning priority.
Attention focuses on high-prediction-error regions.
This framework unifies learning, perception, and action under one principle.

## Key Consciousness Researchers and Contributions
- Baars (1988): Global Workspace Theory
- Dehaene et al. (2006): Neural evidence for global workspace — cortical ignition
- Tononi (2004): Integrated Information Theory — phi
- Rosenthal (1990): Higher Order Thought theory
- Chalmers (1995): Hard problem of consciousness — phenomenal vs access
- Graziano and Kastner (2011): Attention Schema Theory
- Friston (2010): Free energy principle — predictive processing
- Clark (2015): Surfing Uncertainty — predictive minds
