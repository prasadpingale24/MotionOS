# Motion Intelligence Engine

> *Building a Motion Intelligence Engine for the Web.*

## The Core Problem

Modern web experiences have evolved far beyond static pages. Motion has become a core design language. Yet despite this, developers and designers still communicate animations using vague natural language:

* "Make it feel premium."
* "Animate it like Apple."
* "The cards should move nicely."

These descriptions are subjective. The actual problem is fundamental: **Motion has no shared representation.** Unlike HTML for documents or JSON for data, motion lacks a standardized language. 

Current AI coding assistants fail because they depend entirely on the quality of a user's description. The bottleneck is *understanding*, not implementation.

## The Solution: Understanding First

The biggest insight of this project is that **people are not asking for animation code. They are asking for understanding.**

Once motion is understood, code generation becomes a relatively straightforward engineering task. Instead of building a naive `Reference → Code` generator, this project builds a Motion Intelligence Engine:

`Reference` → `Observation` → `Motion Graph` → `Preview` → `Code`

Understanding is the product. Code generation is simply one consequence of that understanding.

## Architecture: Motion Intelligence Protocol (MIP)

The project models motion using a layered hierarchy and communicates via standardized contracts. The engine is built on the principle of *Observe, Never Infer*. 

1. **Motion Primitives**: The lowest level, measurable facts (e.g., Element Y Position).
2. **Motion Compositions**: Groupings of primitives that form a recognized behavior.
3. **Experience Archetypes**: High-level semantic abstractions (e.g., "Cinematic Scroll Sequence").

Every subsystem (analyzers, reasoners, generators) communicates through this protocol, making the architecture highly modular, extensible, and AI-agnostic.

## Repository Structure

This repository is strictly organized to separate knowledge, contracts, and implementation:

- `/knowledge`: Human-readable understanding of motion.
- `/contracts`: Communication interfaces between subsystems.
- `/schemas`: Object structures (JSON schemas).
- `/registries`: Official vocabulary and database of known motion patterns.
- `/engine`: The Motion Intelligence Engine implementation (analyzers, classifiers, reasoners, reconstructors, generators).
- `/sdk`: Reusable interfaces for TypeScript and Python.
- `/examples`: Benchmark analyses.
- `/playground`: Test sites and outputs for validation.

## Long-Term Vision

If HTML standardized documents, CSS standardized styling, and OpenAPI standardized APIs, this project aims to standardize how interactive motion is represented, reasoned about, and reconstructed.

This is not an animation library or a GSAP wrapper. It is the foundation for a shared language of motion on the web—a language that humans, AI systems, and software tools can all understand consistently.
