# motion_primitives.md

# Purpose

This file defines the atomic motion primitives that compose modern web animation systems.

A motion primitive is the smallest meaningful motion behavior that can exist independently and be combined with other primitives to create richer motion experiences.

This file serves as:

* Motion vocabulary for humans
* Classification targets for AI systems
* Building blocks for motion composition graphs
* Detection targets for motion analysis engines
* Reconstruction units for preview generation
* Implementation references for code generation

---

# Primitive Structure

Each primitive follows the schema:

```yaml
name:
category:
description:
user_perception:
trigger_types:
visual_signature:
common_parameters:
commonly_combined_with:
implementation_difficulty:
detection_confidence:
technology_patterns:
examples:
```

---

# CATEGORY: SCROLL-DRIVEN MOTION

---

## Primitive: Scroll Scrubbing

```yaml
name: Scroll Scrubbing

category: Scroll Driven Motion

description:
Animation progress is directly tied to scroll progress.
The user effectively controls the animation timeline.

user_perception:
The animation feels physically attached to scrolling.

trigger_types:
- Scroll Position

visual_signature:
- Motion progresses continuously while scrolling
- Motion reverses when scrolling backwards
- No discrete start/end event

common_parameters:
- Start Point
- End Point
- Scrub Intensity
- Timeline Length

commonly_combined_with:
- Pinning
- Parallax
- Scale Interpolation
- Opacity Interpolation

implementation_difficulty:
Medium

detection_confidence:
High

technology_patterns:
- GSAP ScrollTrigger scrub
- Framer Motion scroll progress

examples:
Apple product reveals
Awwwards storytelling websites
```

---

## Primitive: Pinning

```yaml
name: Pinning

category: Scroll Driven Motion

description:
An element remains fixed while surrounding content continues scrolling.

user_perception:
Creates focus and narrative control.

trigger_types:
- Scroll

visual_signature:
- Section appears frozen
- Scroll continues
- Content changes while position remains fixed

common_parameters:
- Pin Duration
- Pin Start
- Pin End

commonly_combined_with:
- Scroll Scrubbing
- Parallax
- Storytelling Sequences

implementation_difficulty:
Medium

detection_confidence:
Very High
```

---

## Primitive: Parallax

```yaml
name: Parallax

category: Scroll Driven Motion

description:
Multiple layers move at different speeds creating depth perception.

user_perception:
Creates immersion and spatial depth.

trigger_types:
- Scroll
- Cursor Position

visual_signature:
- Background moves slower
- Foreground moves faster
- Independent layer movement

common_parameters:
- Depth Factor
- Layer Count
- Speed Ratios

commonly_combined_with:
- Pinning
- Scroll Scrubbing
- Perspective Effects

implementation_difficulty:
Medium

detection_confidence:
High
```

---

# CATEGORY: REVEAL MOTION

---

## Primitive: Fade Reveal

```yaml
name: Fade Reveal

category: Reveal

description:
Element opacity transitions from invisible to visible.

user_perception:
Smooth introduction of content.

trigger_types:
- Viewport Entry
- Scroll
- Time

visual_signature:
- Opacity 0 → 100%

common_parameters:
- Duration
- Delay
- Easing

commonly_combined_with:
- Translate Reveal
- Stagger
```

---

## Primitive: Translate Reveal

```yaml
name: Translate Reveal

category: Reveal

description:
Element enters viewport through movement.

user_perception:
Content appears to slide into place.

trigger_types:
- Viewport Entry
- Scroll

visual_signature:
- Y-axis movement
- X-axis movement
- Opacity pairing

common_parameters:
- Distance
- Direction
- Duration

commonly_combined_with:
- Fade Reveal
- Stagger
```

---

## Primitive: Mask Reveal

```yaml
name: Mask Reveal

category: Reveal

description:
Content is gradually uncovered through a clipping region.

user_perception:
Feels premium and cinematic.

trigger_types:
- Scroll
- Timeline
- Hover

visual_signature:
- Text emerges from hidden region
- Content appears sliced
- Controlled exposure

common_parameters:
- Direction
- Mask Size
- Reveal Speed

commonly_combined_with:
- Split Text
- Scrubbing
```

---

# CATEGORY: TEXT MOTION

---

## Primitive: Character Stagger

```yaml
name: Character Stagger

category: Text Motion

description:
Characters animate sequentially.

user_perception:
Feels deliberate and premium.

trigger_types:
- Viewport Entry
- Scroll
- Timeline

visual_signature:
- Individual character animation
- Sequential progression

common_parameters:
- Stagger Gap
- Direction
- Animation Style

commonly_combined_with:
- Mask Reveal
- Opacity Reveal
```

---

## Primitive: Word Stagger

```yaml
name: Word Stagger

category: Text Motion

description:
Words animate one after another.

user_perception:
Improves readability while creating motion.

commonly_combined_with:
- Fade Reveal
- Mask Reveal
```

---

## Primitive: Line Reveal

```yaml
name: Line Reveal

category: Text Motion

description:
Entire text lines reveal sequentially.

user_perception:
Editorial storytelling effect.

commonly_combined_with:
- Mask Reveal
- Scroll Scrubbing
```

---

# CATEGORY: INTERPOLATION MOTION

---

## Primitive: Scale Interpolation

```yaml
name: Scale Interpolation

category: Interpolation

description:
Continuous change in element scale.

user_perception:
Creates focus, emphasis, and depth.

visual_signature:
- Growth
- Shrink
- Zoom effects

commonly_combined_with:
- Pinning
- Scrubbing
- Parallax
```

---

## Primitive: Opacity Interpolation

```yaml
name: Opacity Interpolation

category: Interpolation

description:
Continuous transparency change.

commonly_combined_with:
- Scale Interpolation
- Reveal Motion
```

---

## Primitive: Rotation Interpolation

```yaml
name: Rotation Interpolation

category: Interpolation

description:
Continuous angular transformation.

commonly_combined_with:
- Parallax
- Scroll Motion
```

---

# CATEGORY: CURSOR INTERACTION

---

## Primitive: Magnetic Cursor

```yaml
name: Magnetic Cursor

category: Cursor Interaction

description:
Elements attract toward cursor proximity.

user_perception:
Feels tactile and responsive.

trigger_types:
- Mouse Movement

visual_signature:
- Attraction behavior
- Elastic return

commonly_combined_with:
- Hover Effects
- Scale Effects
```

---

## Primitive: Cursor Follower

```yaml
name: Cursor Follower

category: Cursor Interaction

description:
Custom visual element follows cursor movement.

commonly_combined_with:
- Magnetic Cursor
- Blend Modes
```

---

# CATEGORY: VIEWPORT MOTION

---

## Primitive: Viewport Entry Animation

```yaml
name: Viewport Entry

category: Viewport Motion

description:
Animation triggered when element enters viewport.

user_perception:
Content appears progressively while scrolling.

trigger_types:
- Intersection Observer
- Scroll

visual_signature:
- One-time reveal
- Repeat reveal

commonly_combined_with:
- Fade
- Translate
- Scale
```

---

# CATEGORY: STORYTELLING MOTION

---

## Primitive: Section Narrative Transition

```yaml
name: Section Narrative Transition

category: Storytelling

description:
Transition between major storytelling chapters.

user_perception:
Feels like moving through scenes.

commonly_combined_with:
- Pinning
- Scrubbing
- Parallax
```

---

## Primitive: Product Showcase Sequence

```yaml
name: Product Showcase Sequence

category: Storytelling

description:
Product features revealed through coordinated motion timelines.

commonly_combined_with:
- Scale
- Pinning
- Camera Motion
- Opacity Interpolation
```

---

# CATEGORY: ADVANCED MOTION

---

## Primitive: Image Sequence Animation

```yaml
name: Image Sequence

category: Advanced Motion

description:
Frame-by-frame animation controlled by scroll or time.

user_perception:
Cinematic and highly polished.

visual_signature:
- Video-like smoothness
- Frame progression

commonly_combined_with:
- Pinning
- Scroll Scrubbing

implementation_difficulty:
High
```

---

## Primitive: Perspective Depth Motion

```yaml
name: Perspective Depth Motion

category: Advanced Motion

description:
3D spatial movement using perspective transforms.

user_perception:
Creates immersive depth.

commonly_combined_with:
- Parallax
- Rotation
- Scale
```

---

# Future Expansion

Potential target size:

* 50 Core Primitives
* 150 Extended Primitives
* 500+ Classified Patterns

This file should contain only atomic units.

Composition systems belong in:

motion_compositions.md

```
```
