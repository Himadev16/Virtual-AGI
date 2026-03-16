---
name: virtual-agi-coding-standards
description: Use this skill when writing any Python code for the Virtual AGI project. Activates when creating classes, writing async functions, handling errors, logging events, writing tests, or making any coding decision. Ensures all code is consistent, observable, and maintainable.
---

# Virtual AGI Coding Standards

## Always Async
```python
async def process(self, experience: Experience) -> Result:
    result = await self.some_operation(experience)
    return result
```

## Schema First
Define in schemas/ before implementing:
```python
from pydantic import BaseModel
from datetime import datetime
from typing import Optional, List

class Experience(BaseModel):
    id: str
    timestamp: datetime
    experience_type: str
    raw_input: str
    emotional_valence: float   # -1.0 to +1.0
    importance_score: float    # 0.0 to 1.0
    outcome: Optional[dict] = None
    embedding: Optional[List[float]] = None
```

## Error Handling — Never Silent
```python
try:
    result = await self.memory.retrieve(query)
except MemoryRetrievalError as e:
    await self.logger.error(f"Memory retrieval failed: {e}",
                            component="memory")
    await self.self_model.record_failure("memory_retrieval", e)
    return FallbackResult(confidence=0.0)
```

## Logging — Every Cognitive Event
```python
logger.info("experience_processed",
            component="learning",
            experience_id=exp.id,
            importance=exp.importance_score,
            learned=len(new_concepts))
```

## Configuration — Never Hardcode
```python
# All in config/system_config.py
WORKING_MEMORY_CAPACITY = 7       # Miller's Law — cognitive science
SENSORY_IMPORTANCE_THRESHOLD = 0.3
COHERENCE_MINIMUM = 0.6
EWC_LAMBDA = 5000
ECE_TARGET = 0.05
CHECKPOINT_INTERVAL_HOURS = 6
```

## Git Commits — Required Format
```
PASS: [component] - [test name]
IMPL: [component] - [function] - [description]
FIX: [component] - [what broken] - [how fixed]
ARCH: [what changed] - [why]
TEST: [component] - [test name]
```
Commit after EVERY passing test. Immediately.

## Performance Thresholds
- Working memory operations: < 50ms
- Episodic memory retrieval: < 500ms
- Semantic knowledge query: < 2000ms
- State checkpoint: < 10 seconds
- Cognitive loop cycle: < 5000ms

## Testing Pattern
```python
async def test_component_genuine():
    # Original test
    result = await component.process(input_a)
    assert result.correct

    # Anti-simulation: rephrase completely
    result2 = await component.process(rephrased_input_a)
    assert result2.correct  # Must work rephrased

    # Boundary test
    result3 = await component.process(edge_case)
    assert result3.degrades_gracefully  # Not catastrophic failure
```
