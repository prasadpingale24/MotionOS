# motion_compositions.md

# Purpose

A Motion Composition is a reusable arrangement of motion primitives that collectively create a recognizable user experience.

While primitives describe atomic motion behavior, compositions describe how those primitives work together to achieve a visual, emotional, or storytelling goal.

Examples:

* Apple-style product reveals
* Awwwards storytelling sections
* Premium SaaS hero animations
* Interactive feature showcases
* Narrative scroll experiences

This file serves as:

* Motion grammar for the system
* Classification targets for motion analysis
* Reconstruction blueprints
* Preview generation templates
* Human-understandable motion patterns

---

# Composition Structure

Each composition follows:

```yaml
name:
category:
goal:
complexity:
confidence_signals:
required_primitives:
optional_primitives:
relationships:
user_perception:
modification_parameters:
implementation_difficulty:
commonly_seen_in:
```

---

# CATEGORY: HERO COMPOSITIONS

---

## Composition: Premium Hero Reveal

```yaml
name: Premium Hero Reveal

category: Hero

goal:
Establish product importance and create a memorable first impression.

complexity:
Medium

required_primitives:
  - Viewport Entry
  - Character Stagger
  - Opacity Interpolation

optional_primitives:
  - Scale Interpolation
  - Mask Reveal

relationships:
  Headline
      ↓
  Character Stagger
      ↓
  CTA Fade Reveal
      ↓
  Supporting Elements Reveal

user_perception:
Premium
Intentional
Polished

modification_parameters:
  - Reveal Speed
  - Stagger Amount
  - Scale Intensity

commonly_seen_in:
  - SaaS Landing Pages
  - Startup Websites
```

---

## Composition: Cinematic Product Hero

```yaml
name: Cinematic Product Hero

category: Hero

goal:
Create product focus through scroll-driven storytelling.

complexity:
High

required_primitives:
  - Pinning
  - Scroll Scrubbing
  - Scale Interpolation

optional_primitives:
  - Rotation
  - Opacity Interpolation

relationships:
  Hero Pin
      ↓
  Product Scale
      ↓
  Product Focus
      ↓
  Section Transition

user_perception:
Luxury
Apple-like
Immersive

commonly_seen_in:
  - Product Launches
  - Hardware Websites
```

---

# CATEGORY: STORYTELLING COMPOSITIONS

---

## Composition: Scrollytelling Narrative

```yaml
name: Scrollytelling Narrative

category: Storytelling

goal:
Tell a story progressively as the user scrolls.

complexity:
High

required_primitives:
  - Pinning
  - Scroll Scrubbing
  - Opacity Interpolation

optional_primitives:
  - Parallax
  - Mask Reveal

relationships:
  Scroll
      ↓
  Narrative Progress
      ↓
  Scene Change
      ↓
  Information Reveal

user_perception:
Guided
Editorial
Immersive

commonly_seen_in:
  - Awwwards Winners
  - Editorial Experiences
```

---

## Composition: Chapter Transition

```yaml
name: Chapter Transition

category: Storytelling

goal:
Separate major narrative sections.

complexity:
Medium

required_primitives:
  - Opacity Interpolation
  - Translate Reveal

optional_primitives:
  - Scale Interpolation

relationships:
  Section Exit
      ↓
  Transition Layer
      ↓
  Section Entry

user_perception:
Seamless
Narrative
Controlled
```

---

# CATEGORY: DEPTH COMPOSITIONS

---

## Composition: Layered Parallax Scene

```yaml
name: Layered Parallax Scene

category: Depth

goal:
Create perceived depth using multiple movement layers.

complexity:
Medium

required_primitives:
  - Parallax

optional_primitives:
  - Scale Interpolation
  - Opacity Interpolation

relationships:
  Background Layer
      ↓ slower

  Mid Layer
      ↓ medium

  Foreground Layer
      ↓ faster

user_perception:
Depth
Immersion
Spatial Awareness

modification_parameters:
  - Layer Count
  - Depth Strength
  - Speed Ratios
```

---

## Composition: Perspective Camera Motion

```yaml
name: Perspective Camera Motion

category: Depth

goal:
Simulate camera movement through space.

complexity:
High

required_primitives:
  - Perspective Depth Motion
  - Scale Interpolation

optional_primitives:
  - Rotation

relationships:
  Camera Movement
      ↓
  Layer Response
      ↓
  Depth Perception

user_perception:
Cinematic
3D
Premium
```

---

# CATEGORY: TEXT COMPOSITIONS

---

## Composition: Editorial Headline Reveal

```yaml
name: Editorial Headline Reveal

category: Text

goal:
Present important messaging dramatically.

complexity:
Medium

required_primitives:
  - Line Reveal
  - Mask Reveal

optional_primitives:
  - Character Stagger

relationships:
  Hidden Text
      ↓
  Mask Movement
      ↓
  Line Appearance

user_perception:
Elegant
Editorial
Premium

commonly_seen_in:
  - Agencies
  - Fashion Websites
```

---

## Composition: SplitText Narrative

```yaml
name: SplitText Narrative

category: Text

goal:
Create storytelling through progressive text animation.

complexity:
High

required_primitives:
  - Character Stagger
  - Scroll Scrubbing

optional_primitives:
  - Opacity Interpolation

relationships:
  Scroll Progress
      ↓
  Character Progress
      ↓
  Reading Flow

user_perception:
Controlled
Intentional
Story-driven
```

---

# CATEGORY: PRODUCT SHOWCASE

---

## Composition: Product Feature Journey

```yaml
name: Product Feature Journey

category: Product Showcase

goal:
Reveal product capabilities sequentially.

complexity:
High

required_primitives:
  - Scroll Scrubbing
  - Pinning
  - Scale Interpolation

optional_primitives:
  - Opacity Interpolation
  - Rotation

relationships:
  Feature A
      ↓
  Feature B
      ↓
  Feature C
      ↓
  CTA

user_perception:
Educational
Interactive
Guided

commonly_seen_in:
  - SaaS Products
  - Product Marketing
```

---

## Composition: Device Showcase

```yaml
name: Device Showcase

category: Product Showcase

goal:
Highlight physical product design.

complexity:
High

required_primitives:
  - Rotation
  - Scale Interpolation

optional_primitives:
  - Perspective Motion

relationships:
  Device Rotation
      ↓
  Detail Focus
      ↓
  Feature Highlight

user_perception:
Premium
Technical
Luxurious
```

---

# CATEGORY: INTERACTIVE COMPOSITIONS

---

## Composition: Magnetic Interaction System

```yaml
name: Magnetic Interaction System

category: Interactive

goal:
Increase engagement and responsiveness.

complexity:
Medium

required_primitives:
  - Magnetic Cursor

optional_primitives:
  - Scale Interpolation
  - Cursor Follower

relationships:
  Cursor Approach
      ↓
  Attraction Force
      ↓
  Elastic Return

user_perception:
Playful
Premium
Responsive
```

---

## Composition: Interactive Showcase Grid

```yaml
name: Interactive Showcase Grid

category: Interactive

goal:
Encourage exploration of content.

complexity:
Medium

required_primitives:
  - Viewport Entry
  - Scale Interpolation

optional_primitives:
  - Magnetic Cursor

relationships:
  Hover
      ↓
  Scale
      ↓
  Detail Reveal

user_perception:
Modern
Interactive
Discoverable
```

---

# CATEGORY: ADVANCED COMPOSITIONS

---

## Composition: Apple Product Story

```yaml
name: Apple Product Story

category: Advanced

goal:
Combine product storytelling with cinematic motion.

complexity:
Very High

required_primitives:
  - Pinning
  - Scroll Scrubbing
  - Scale Interpolation
  - Opacity Interpolation

optional_primitives:
  - Image Sequence
  - Perspective Motion

relationships:
  Product Intro
      ↓
  Product Focus
      ↓
  Product Exploration
      ↓
  Product Reveal
      ↓
  Product CTA

user_perception:
World-class
Cinematic
Highly Polished

implementation_difficulty:
Very High
```

---

## Composition: Awwwards Narrative Experience

```yaml
name: Awwwards Narrative Experience

category: Advanced

goal:
Create a memorable immersive storytelling experience.

complexity:
Very High

required_primitives:
  - Pinning
  - Scroll Scrubbing
  - Parallax
  - Mask Reveal

optional_primitives:
  - Character Stagger
  - Perspective Motion
  - Image Sequence

relationships:
  Narrative Chapter
      ↓
  Scene Transition
      ↓
  Depth Layering
      ↓
  Story Progression

user_perception:
Immersive
Award-worthy
Experiential

implementation_difficulty:
Very High
```

---

# Future Evolution

Current Target:
20–30 Core Compositions

Future Target:
100–200 Compositions

Composition Hierarchy:

Primitive
↓
Composition
↓
Motion System
↓
Website Experience

Examples:

Parallax
↓
Layered Parallax Scene
↓
Scrollytelling Narrative
↓
Awwwards Narrative Experience

This file should contain reusable motion patterns.

Specific website mappings belong in:

motion_examples.md

```
```
