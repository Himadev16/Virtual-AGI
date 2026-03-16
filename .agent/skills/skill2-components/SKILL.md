---
name: virtual-agi-components
description: Use this skill when implementing any specific component of Virtual AGI — runtime engine, memory layers, learning engine, causal reasoning, self model, goal architecture, emotion system, integration layer, or knowledge base. Activates when writing component code, implementing algorithms, or asking how a specific component should work.
---

# Virtual AGI Component Specifications

## Component 1: Continuous Runtime Engine
Never resets. Always running. State survives crashes. Checkpoint every 6 hours.
```python
async def cognitive_loop(self):
    while self.running:  # Never False
        experience = await self.perceive()
        attended = await self.attend(experience)
        context = await self.memory.retrieve(attended)
        reasoning = await self.reasoning.process(attended, context)
        confidence = await self.self_model.evaluate(reasoning)
        decision = await self.goals.decide(reasoning, confidence)
        outcome = await self.act(decision)
        await self.learn(experience, outcome)
        await self.self_model.reflect(outcome)
        if self.is_idle():
            await self.memory.consolidate()
```

## Component 2: Memory System — Five Layers
- **Sensory Buffer:** Importance threshold 0.3. Below = discard. Capacity = 100.
- **Working Memory:** Hard capacity = 7 items. Priority queue eviction. TTL = 30 min.
- **Episodic Memory:** Vector database. Store ALL experiences including failures.
- **Semantic Memory:** Graph database. Nodes = concepts. Edges = relationships.
- **Procedural Memory:** Skill patterns with success AND failure rate tracking.

Ebbinghaus consolidation:
```python
retention = math.exp(-time_since_access / stability)
# Successful retrieval: stability *= 2.0
# retention < 0.2: consolidate or prune
```

Store failures equally (ReasoningBank principle):
```python
successes = await search(query, outcome='success', limit=3)
failures = await search(query, outcome='failure', limit=3)
return successes + failures  # Both equally important
```

## Component 3: Learning Engine — HOPE Architecture
Multi-frequency Continuum Memory System:
```python
self.fast_memory   = FastModule(update_rate=1.0)    # every experience
self.medium_memory = MediumModule(update_rate=0.1)  # every 10
self.slow_memory   = SlowModule(update_rate=0.01)   # every 100
self.permanent     = PermanentModule(update_rate=0.001)
```
EWC protection: `ewc_loss = new_loss + (5000/2) * sum(fisher[n] * (param - old[n])**2)`
Benchmark target: >80% retention on Split-CIFAR-100.

## Component 4: Causal Reasoning — Three Levels
- Level A: P(Y|X) — association, correlation
- Level B: P(Y|do(X)) — intervention, do-calculus
- Level C: P(Y_x|X',Y') — counterfactual
Use DoWhy library for Level B and C. Never confuse correlation with causation.

## Component 5: Self Model — Dual Monitor
Monitor 1 (output): calibration, contradiction detection.
Monitor 2 (process): independently estimates what reasoning should have been.
Both must agree. Divergence = flag potential covert reasoning.
ECE target: below 0.05. Temperature scaling as calibration method.

## Component 6: Goal Architecture
Goals emerge from values + experience + emotion. Never from prompts alone.
Alignment monitor — three checks ALL must pass:
```python
reasoning_alignment = check_reasoning_vs_goal(scratchpad, stated_goal)
action_alignment = check_action_vs_goal(action, stated_goal)
faithfulness = check_reasoning_predicts_action(scratchpad, action)
# ANY failure → flag before executing
```

## Component 7: Emotion System
Valence = goal_alignment*0.5 + prediction_accuracy*0.2 + value_alignment*0.3
Memory encoding boost = abs(valence) * 2.0
Five analogs: curiosity, satisfaction, frustration, interest, discomfort.

## Component 8: Integration Layer
Global Workspace broadcasting — all components compete, winner broadcasts to all.
Coherence score = mean(temporal + knowledge + internal coherence).
Below 0.6 = trigger coherence restoration immediately.

## Component 9: Knowledge Base
Neo4j graph. Node types: Concept, Experience, CausalModel, Goal, Value, Skill.
Key edges: CAUSES (strength + confidence), PART_OF, SIMILAR_TO, CONTRADICTS, TRANSFERS_TO.
