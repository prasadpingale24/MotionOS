# Motion Observation Contract (MOC)

Version: 1.0

---

# Purpose

The Motion Observation Contract defines the canonical interface between any Observation Engine and the Motion Intelligence Engine.

An Observation Engine may be implemented using:

- Playwright
- Browser Runtime Instrumentation
- Computer Vision
- AI Vision Models
- Human Annotation
- Future Technologies

Regardless of implementation, every engine MUST produce observations conforming to this specification.

The Motion Intelligence Engine MUST never depend on a specific observation technology.

Instead, it consumes standardized observations.

---

# Design Principles

1. Observe, Never Infer

Observations MUST describe measurable facts.

Example:

✓ Element Y Position

✗ Pinning

Pinning is an inference.

---

2. Multiple Measurement Strategies

Every observation SHOULD support multiple acquisition methods.

Example

Position

DOM

Video

Runtime

Human

---

3. Confidence Is Mandatory

Every observation MUST include confidence.

Never assume certainty.

---

4. Missing Data Is Allowed

Observation engines MAY return

UNKNOWN

rather than guessing.

---

5. Deterministic Schema

Every analyzer MUST produce identical JSON structure.

---

# Observation Categories

The observation engine SHALL classify observations into:

Geometry

Motion

Visibility

Scroll

Timeline

Interaction

Hierarchy

Text

Rendering

Runtime

Narrative

---

# Observation Schema

Every observation MUST follow:

```yaml
id:

category:

name:

description:

type:

value:

unit:

source:

timestamp:

confidence:

measurement_method:

dependencies:

limitations:

metadata:
```

---

Example

```yaml
id:
OBS-0007

category:
Geometry

name:
Element Position

description:
Current viewport position of element.

type:
Vector2

value:

x: 340

y: 521

unit:
Pixels

source:
DOM

timestamp:
2356ms

confidence:
0.99

measurement_method:
Bounding Client Rect

dependencies:
None

limitations:
Transforms inside canvas not observable.

metadata:

element_id:
hero-title
```

---

# CATEGORY

Geometry

---

Observation

Element Position

Purpose

Determine current viewport position.

Sources

DOM

Video

Runtime

Human

Value Type

Vector2

Measurement Methods

getBoundingClientRect()

Video Tracking

Optical Flow

Manual

Used By

Translate

Parallax

Cursor Follow

Confidence

DOM

99%

Video

82%

Human

95%

Failure Modes

Canvas

WebGL

SVG Transform Edge Cases

---

Observation

Element Scale

Purpose

Measure visual scaling.

Value

Float

Example

1.0

1.5

0.8

Used By

Scale

Zoom

Camera Motion

---

Observation

Rotation

Purpose

Measure angular transformation.

Used By

Rotation

Perspective

Card Flip

---

Observation

Bounding Rectangle

Purpose

Measure visible occupied area.

---

Observation

Perspective Depth

Purpose

Estimate visual depth.

---

# CATEGORY

Motion

---

Observation

Velocity

Purpose

Measure positional change over time.

Value

Pixels Per Second

Used By

Translate

Parallax

Momentum

---

Observation

Acceleration

---

Observation

Motion Direction

---

Observation

Motion Continuity

---

Observation

Elastic Overshoot

---

Observation

Motion Curve

---

Observation

Oscillation

---

# CATEGORY

Visibility

---

Observation

Opacity

Observation

Blur

Observation

Brightness

Observation

Clip Path

Observation

Mask Progress

Observation

Filter

Observation

Visibility State

---

# CATEGORY

Scroll

---

Observation

Viewport Entry

Observation

Viewport Exit

Observation

Scroll Progress

Observation

Scroll Dependency

Observation

Pinned Duration

Observation

Scroll Velocity

Observation

Scroll Correlation

Observation

Scroll Timeline

---

# CATEGORY

Timeline

---

Observation

Animation Start

Observation

Animation End

Observation

Animation Duration

Observation

Animation Delay

Observation

Animation Repeat

Observation

Animation Direction

Observation

Animation Synchronization

---

# CATEGORY

Interaction

---

Observation

Hover State

Observation

Cursor Position

Observation

Cursor Attraction

Observation

Click Trigger

Observation

Touch Trigger

Observation

Drag Trigger

Observation

Focus Trigger

Observation

Keyboard Trigger

---

# CATEGORY

Hierarchy

---

Observation

Parent Child Motion

Observation

Independent Motion

Observation

Shared Timeline

Observation

Nested Animation

Observation

Layer Ordering

Observation

Motion Synchronization

---

# CATEGORY

Text

---

Observation

Character Reveal

Observation

Word Reveal

Observation

Line Reveal

Observation

Split Type

Observation

Reading Direction

Observation

Mask Direction

Observation

Typing Progress

---

# CATEGORY

Rendering

---

Observation

Transform Matrix

Observation

Z Index

Observation

Perspective Matrix

Observation

CSS Transform

Observation

Filter Chain

Observation

Blend Mode

Observation

Backface Visibility

---

# CATEGORY

Runtime

---

Observation

CSS Animation

Observation

CSS Transition

Observation

requestAnimationFrame

Observation

Web Animations API

Observation

IntersectionObserver

Observation

MutationObserver

Observation

GSAP Presence

Observation

GSAP Timeline Count

Observation

ScrollTrigger Presence

Observation

Lenis Presence

Observation

Locomotive Presence

Observation

Motion One Presence

Observation

Framer Motion Presence

---

# CATEGORY

Narrative

These observations describe page structure rather than animation.

Observation

Scene Count

Observation

Narrative Chapters

Observation

Section Transition

Observation

Pinned Narrative Regions

Observation

Story Progression Direction

Observation

Interaction Density

---

# Observation Lifecycle

Website

↓

Measurement

↓

Raw Observation

↓

Normalized Observation

↓

Validated Observation

↓

Motion Graph

Observation engines MUST stop at

Validated Observation.

Inference belongs to the Motion Intelligence Engine.

---

# Confidence Specification

Every observation MUST include

Confidence

Range

0.0

↓

1.0

Example

0.98

Very High

0.72

Moderate

0.43

Low

0.12

Unknown

---

# Source Priority

When multiple sources disagree

Runtime

↓

DOM

↓

Playwright

↓

Video

↓

AI Vision

↓

Human Confirmation

This priority MAY evolve.

---

# Future Compatibility

Observation engines SHOULD be replaceable.

Adding a new observation technology MUST NOT require changes to:

Motion Primitives

Motion Compositions

Experience Archetypes

Motion Graph

Only the Observation Engine changes.

---

# Contract Summary

Observation Engine

↓

Observation Contract

↓

Motion Intelligence Engine

↓

Primitive Classification

↓

Composition Classification

↓

Experience Classification

↓

Preview Generation

↓

Code Generation

This contract is the foundation of the Motion Intelligence architecture.

Every future analyzer MUST implement this specification.