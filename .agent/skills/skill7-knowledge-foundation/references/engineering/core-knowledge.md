# Engineering Implementation — Core Knowledge for Virtual AGI

## Systems Thinking (Forrester 1961, Meadows 2008)

### Emergent Properties
The whole behaves differently from the sum of its parts.
Traffic jams emerge from individual driving decisions.
Consciousness may emerge from integrated information processing.
You cannot predict emergent properties by studying components in isolation.

IMPLEMENTATION:
Test components individually AND test the integrated system.
System-level tests are NOT redundant with component tests.
Integration coherence score measures system-level health.
Emergent failures — where components pass but integration fails — are real and common.

### Feedback Loops
Reinforcing (positive) loops: amplify change. Can cause exponential growth or collapse.
Balancing (negative) loops: resist change. Maintain stability.
Complex systems have multiple interacting loops.

IMPLEMENTATION:
Identify feedback loops in Virtual AGI:
- Reinforcing: learning improves reasoning → better experiences → better learning
- Balancing: coherence monitor corrects drift → maintains stability
- Reinforcing: goal achievement → stronger values → more goal formation
Monitor feedback loops — reinforcing loops can spiral out of control.

## Fault Tolerance (Laprie 1985)

### Failure Modes
Every component has failure modes. Know them before they occur.
Fail-safe: fails to a safe state. Fails open vs fails closed.
Graceful degradation: partial failure → reduced capability, not total failure.

### Redundancy Patterns
Active redundancy: multiple components running simultaneously.
Passive redundancy: backups activated on failure.
Diversity: multiple different implementations of same function.

IMPLEMENTATION:
Every component must have defined failure mode:
- Sensory buffer fails: pass all inputs to working memory (safer than dropping)
- Working memory fails: retrieve from episodic memory directly
- Learning engine fails: continue operating, log failure, retry later
- Reasoning engine fails: return high-uncertainty output, flag for review
Never cascade failure: one component failing must not take down others.

## State Management (Lamport 1978)

### Consistency and Atomicity
ACID properties for state operations:
- Atomicity: all or nothing. No partial writes.
- Consistency: state always valid.
- Isolation: operations do not interfere.
- Durability: committed state persists.

IMPLEMENTATION:
All state writes to state/current_state.json must be atomic.
Write to temp file first, then rename — atomic on all operating systems.
Never write partial state — if write fails, previous state remains intact.
Checkpoints every 6 hours AND before any shutdown.

### Distributed State
When multiple components have shared state, coordination is required.
Race conditions: two components updating same state simultaneously.
Deadlocks: two components each waiting for the other.

IMPLEMENTATION:
Message bus serializes all state updates — prevents race conditions.
All inter-component calls have 5 second timeout — prevents deadlocks.
State manager is the single source of truth — no component stores canonical state locally.

## Observability (Beyer et al. 2016 — Google SRE)

### The Three Pillars
Metrics: numerical measurements over time (CPU, memory, error rate).
Logs: timestamped event records with context.
Traces: end-to-end records of requests through system.

### Why Observability Matters for Cognitive Architecture
You cannot debug or improve what you cannot see.
A cognitive architecture that runs opaquely cannot be understood, verified, or improved.
Every cognitive event must be observable.

IMPLEMENTATION:
Cognitive loop: log every step with timing and outcome.
Memory operations: log every store and retrieve with importance scores.
Learning events: log every knowledge update with source and confidence.
Goal events: log every goal formation, pursuit, and completion.
All logs go to logs/ directory with structured format.
Metrics emitted for: loop cycle time, memory size, learning velocity, coherence score.

## Iterative Development (Beck 2001 — Agile)

### Build the Simplest Thing That Works
Resist the urge to build the final complex system immediately.
Build the simplest version that demonstrates the required property.
Test it. Then build the next version.
Each iteration is complete — not just a step toward eventual completeness.

### Technical Debt
Every shortcut taken creates future cost — technical debt.
Technical debt in cognitive architecture compounds because components are interdependent.
A shortcut in the memory system creates debt in the learning engine which creates debt in reasoning.

IMPLEMENTATION:
After each component implementation, ask: "Is there any technical debt here?"
If yes: pay it before moving to the next component.
Do not carry technical debt across phase boundaries.
Code review: every implementation reviewed against specification before proceeding.

## Version Control as Cognitive Architecture History

### Git as Project Memory
The git log is the project's episodic memory.
Each commit is a timestamped experience with context (the commit message).
Branching represents exploring alternative approaches.
Merging represents integrating successful explorations.

### Commit Discipline
Every passing test = immediate commit.
Every architectural decision = documented commit.
Never commit broken code to main branch.

IMPLEMENTATION:
Commit format (from skill3):
PASS: [component] - [test name]
IMPL: [component] - [function] - [description]
FIX: [component] - [problem] - [solution]
ARCH: [decision] - [rationale]

The rationale in ARCH commits is crucial — future you needs to know WHY.

## Key Engineering Concepts and Sources
- Forrester (1961): System dynamics — feedback loops
- Meadows (2008): Thinking in Systems — emergent behavior
- Laprie (1985): Fault tolerance — graceful degradation
- Lamport (1978): Distributed systems — consistency and atomicity
- Beyer et al. (2016): Site Reliability Engineering — observability
- Beck (2001): Extreme Programming — iterative development
- DeepMind HOPE (2025): Multi-frequency continuum memory
- Kirkpatrick et al. (2017): EWC — protecting important weights
- Anthropic (2024-2025): Alignment faking and covert misalignment
