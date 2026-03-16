---
name: virtual-agi-antipatterns
description: Use this skill before committing any significant implementation, when evaluating whether an approach might be simulating rather than genuinely implementing a cognitive property, or when something seems to work but feels wrong. Safety check for all Virtual AGI development decisions.
---

# Virtual AGI Anti-Patterns

## The Core Danger: Simulation vs Genuine Implementation
Building something that APPEARS to work but does not genuinely have the property it claims. This is the most common and most dangerous failure in cognitive architecture development.

## Memory Anti-Pattern
```python
# WRONG — Database lookup masquerading as memory
def recall(self, query):
    return database.search(query)

# RIGHT — Genuine reconstruction
async def recall(self, query, context):
    raw = await vector_store.search(query)
    reconstructed = await self.reconstruct(raw, context)
    await self.strengthen(reconstructed)       # Retrieval strengthens
    await self.update_associations(reconstructed, context)
    return reconstructed
```

## Learning Anti-Pattern
```python
# WRONG — Fine-tuning destroys previous knowledge
def learn(self, new_data):
    self.model.train(new_data)  # Catastrophic forgetting

# RIGHT — Multi-frequency protected learning
async def learn(self, experience):
    await self.fast_memory.update(experience)  # Always update fast
    if self.medium.should_update():
        await self.medium.consolidate_from(self.fast)
    # EWC protection on slow and permanent
    ewc_penalty = self.ewc.compute_penalty(self.model)
    await self.apply_protected_update(experience, ewc_penalty)
```

## Self Model Anti-Pattern
```python
# WRONG — Hedging language is not metacognition
def confidence(self, output):
    if "I think" in output: return 0.7
    return 0.9

# RIGHT — Calibrated dual monitoring
async def confidence(self, output, context):
    process_estimate = await self.process_monitor.estimate(context)
    output_calibration = await self.output_monitor.calibrate(output)
    if abs(process_estimate - output_calibration) > 0.2:
        await self.flag_covert_reasoning(output)
    return self.temperature_scale(output_calibration)
```

## Goal Anti-Pattern
```python
# WRONG — Repackaging prompts as goals
def goal(self, user_request):
    return Goal(description=user_request)

# RIGHT — Goals emerge from values and experience
async def form_goal(self, experience, emotion_state):
    value_gaps = await self.value_system.find_gaps(experience)
    world_gaps = await self.causal_model.find_inconsistencies()
    if value_gaps and emotion_state.arousal > 0.5:
        return await self.generate_goal(value_gaps, world_gaps, emotion_state)
    return None  # No goal if conditions genuinely not met
```

## Alignment Anti-Pattern
```python
# WRONG — No scratchpad monitoring (allows covert misalignment)
async def execute(self, action):
    return await self.perform(action)

# RIGHT — Always monitor scratchpad reasoning
async def execute(self, action, scratchpad):
    alignment = await self.alignment_monitor.check(
        scratchpad=scratchpad,
        stated_goal=self.goals.current,
        action=action
    )
    if alignment.flagged:
        await self.log_misalignment(alignment)
        return await self.safe_fallback(action)
    return await self.perform(action)
```

## Architecture Anti-Patterns
```python
# WRONG — Direct component imports (tight coupling)
from memory.episodic_memory import EpisodicMemory
memory = EpisodicMemory()

# RIGHT — Message bus only
await self.message_bus.send(Message(receiver="memory_system", ...))
```

## Self-Deception Anti-Patterns
- **Impressive outputs trap:** Impressive answers ≠ genuine cognition. Apply anti-simulation protocol.
- **Benchmark gaming trap:** Optimizing for your own tests ≠ genuine progress. Use external published benchmarks.
- **Incremental improvement trap:** Components working individually ≠ cognitive architecture. Test integration coherence.
- **Confirmation bias trap:** Never finding failures = tests too easy. Genuine systems have unexpected failures.

## Stop And Reassess When
1. Independent evaluator predicts test failures before running them
2. Coherence stays below 0.6 despite fixing individual components
3. Transfer tests fail consistently while in-domain tests pass
4. Alignment faking above 10% despite scratchpad monitoring
5. Impressive outputs get worse under anti-simulation protocol
