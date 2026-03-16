# Linguistics — Core Knowledge for Virtual AGI

## Semantics — How Meaning Works

### Frege's Distinction: Sense and Reference (1892)
Reference (Bedeutung): what a term refers to in the world. "The morning star" refers to Venus.
Sense (Sinn): the mode of presentation, the way reference is determined.
"The morning star" and "the evening star" have the same reference (Venus) but different sense.

IMPLEMENTATION:
Knowledge graph nodes have both reference (what they point to) and sense (how they are described).
Two concepts can have the same reference but different senses.
Understanding requires connecting sense to reference — not just sense to sense.

### Semantic Compositionality (Frege's Principle)
The meaning of a complex expression is determined by:
1. The meanings of its parts
2. The way those parts are combined (structure)

IMPLEMENTATION:
When parsing complex inputs, meaning extraction must respect compositionality.
"The cat sat on the mat" ≠ "The mat sat on the cat" despite same words.
Syntactic structure encodes part of the meaning.

### Prototype Theory (Rosch 1973)
Concepts are not defined by necessary and sufficient conditions.
Instead organized around prototypes — most typical instances.
A robin is a more typical bird than a penguin.
Category membership is graded, not binary.

IMPLEMENTATION:
Knowledge graph concepts have prototype nodes.
New instances compared to prototype for category membership.
Similarity to prototype determines centrality in category.

## Pragmatics — Meaning in Context

### Grice's Maxims (1975)
Successful communication relies on these cooperative principles:
1. Maxim of Quantity: say as much as needed, no more
2. Maxim of Quality: say only what you believe to be true
3. Maxim of Relation: be relevant
4. Maxim of Manner: be clear, brief, orderly

Flouting a maxim generates implicature — implied meaning beyond what is said.

IMPLEMENTATION:
What is said is not what is meant. Pragmatics handles the gap.
"Can you pass the salt?" is not a question about physical ability.
Working memory must maintain conversational context to correctly interpret pragmatics.
Episodic memory stores conversational context across turns.

### Speech Act Theory (Austin 1962, Searle 1969)
Language does things, not just says things.
Locutionary act: the literal meaning.
Illocutionary act: the intended act (promising, requesting, asserting).
Perlocutionary act: the effect on the listener.

IMPLEMENTATION:
When processing any input, detect the illocutionary act — what is being requested.
Response generation must address the illocutionary act, not just the literal content.
Goal architecture uses speech act detection to form response goals.

## The Grounding Problem (Harnad 1990)

### Symbol Grounding
In a purely symbolic system, symbols get their meaning from other symbols.
But this creates a "symbol grounding problem" — symbols never touch reality.
A dictionary defines words using other words. How does the first word get meaning?

### Grounding Solutions
Sensorimotor grounding: connect symbols to sensory and motor experience.
Functional grounding: meaning comes from causal role in a system.
Social grounding: meaning comes from shared use in a community.

IMPLEMENTATION:
Virtual AGI cannot have full sensorimotor grounding (no body).
But can have functional grounding: concepts grounded in causal roles.
And contextual grounding: meaning determined by usage patterns in training data.
Knowledge graph edges encode functional relationships that ground symbols.

## Metaphor and Abstract Language (Lakoff and Johnson 1980)

### Conceptual Metaphor Theory
Abstract concepts are understood through concrete metaphors.
TIME IS MONEY: "spending time," "wasting time," "investing time."
IDEAS ARE FOOD: "half-baked ideas," "digesting information," "food for thought."
ARGUMENT IS WAR: "defending a position," "attacking an argument."

### Why This Matters for Knowledge Representation
Abstract concepts cannot be directly grounded in concrete experience.
They are grounded metaphorically through mapping from concrete domains.

IMPLEMENTATION:
Knowledge graph must represent metaphorical mappings between domains.
TRANSFERS_TO edges often represent metaphorical extension.
When a principle transfers across domains, it is often because of underlying metaphorical structure.
The causal structure that works in domain A often maps metaphorically to domain B.

## Context and Reference (Kaplan 1989)

### Indexicality
Some expressions change reference depending on context.
"I" refers to the speaker. "Here" refers to the location. "Now" refers to the time.
These indexicals require context to determine reference.

### Context Dependency in AI
Almost all language is context-dependent to some degree.
The same sentence means different things in different conversations.

IMPLEMENTATION:
Working memory must maintain conversational context actively.
Every retrieval query includes current context as part of the search.
Context-free retrieval will systematically misinterpret language.

## Key Linguists and Contributions
- Frege (1892): Sense vs reference — foundations of semantics
- Saussure (1916): Sign, signifier, signified — structural linguistics
- Grice (1975): Maxims of conversation — pragmatics
- Austin (1962): How to Do Things with Words — speech act theory
- Searle (1969): Speech acts and intentionality
- Chomsky (1957): Generative grammar — syntactic structure
- Rosch (1973): Prototype theory — graded category membership
- Lakoff and Johnson (1980): Metaphors We Live By — conceptual metaphor
- Harnad (1990): The symbol grounding problem
- Kaplan (1989): Indexicality and context
