---
name: virtual-agi-architecture
description: Use this skill when implementing any component of the Virtual AGI system, creating new files, designing module structure, setting up the project, or making any architectural decision. Activates for all Virtual AGI development work.
---

# Virtual AGI Architecture

## Project Identity
Virtual AGI — a software-only system that learns, reasons, corrects itself, and grows exactly as a human mind does, existing purely in digital form. No physical body. The goal is Virtual AGI.

## Complete Folder Structure
```
virtual_agi/
├── core/
│   ├── runtime_engine.py
│   ├── cognitive_loop.py
│   ├── message_bus.py
│   ├── state_manager.py
│   └── lifecycle_manager.py
├── memory/
│   ├── memory_system.py
│   ├── sensory_buffer.py
│   ├── working_memory.py
│   ├── episodic_memory.py
│   ├── semantic_memory.py
│   ├── procedural_memory.py
│   └── consolidation.py
├── knowledge/
│   ├── knowledge_base.py
│   ├── graph_manager.py
│   ├── concept_manager.py
│   └── relationship_manager.py
├── learning/
│   ├── learning_engine.py
│   ├── continuum_memory.py
│   ├── ewc_learner.py
│   ├── reasoning_bank.py
│   └── transfer_engine.py
├── reasoning/
│   ├── reasoning_engine.py
│   ├── causal_modeler.py
│   ├── intervention_reasoner.py
│   └── counterfactual_engine.py
├── self_model/
│   ├── self_model_engine.py
│   ├── confidence_tracker.py
│   ├── error_detector.py
│   └── metacognitive_monitor.py
├── goals/
│   ├── goal_architecture.py
│   ├── goal_generator.py
│   ├── goal_pursuer.py
│   ├── value_system.py
│   └── alignment_monitor.py
├── emotion/
│   ├── emotion_system.py
│   ├── valence_calculator.py
│   └── motivation_driver.py
├── integration/
│   ├── integration_layer.py
│   ├── conflict_resolver.py
│   ├── coherence_monitor.py
│   └── attention_controller.py
├── storage/
│   ├── vector_store.py
│   ├── graph_store.py
│   ├── redis_store.py
│   └── sqlite_store.py
├── schemas/
│   ├── memory_schemas.py
│   ├── goal_schemas.py
│   ├── causal_schemas.py
│   └── message_schemas.py
├── tests/
├── config/
├── logs/
├── state/
├── main.py
└── PROGRESS.md
```

## Architecture Rules — Never Violate

1. ALL inter-component communication through message_bus.py only
2. ALL state persisted to state/ directory continuously
3. ALL memory operations through memory_system.py — never direct database calls
4. WORKING MEMORY hard capacity = 7 items (cognitive science basis)
5. EVERY experience stored as both success AND failure pattern
6. NEVER import one component directly from another — message bus only

## The 12-Step Cognitive Loop
```
PERCEIVE → ATTEND → RETRIEVE → REASON →
EVALUATE → DECIDE → ACT → OBSERVE →
LEARN → REFLECT → CONSOLIDATE → RETURN
```
This loop never stops. It is the continuous existence of Virtual AGI.

## Message Bus Pattern
```python
await message_bus.send(Message(
    sender="component_name",
    receiver="target",  # or "ALL"
    message_type="TYPE",
    priority="critical|high|normal|background",
    payload={...}
))
```
