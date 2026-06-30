# motion_experience_archetypes.md

# Purpose

A Motion Experience Archetype represents a recurring family of interactive web experiences.

Unlike Motion Compositions, which describe reusable arrangements of motion primitives, an Experience Archetype describes the overall personality, intent, pacing, interaction philosophy, and emotional response of an entire digital experience.

Think of archetypes as design languages.

Many different websites can belong to the same archetype while using different implementations.

This file serves as:

* High-level classifier for motion analysis
* Search space reducer for AI reconstruction
* UX personality library
* Inspiration categorization system
* Recommendation engine
* Creative ideation framework

---

# Archetype Schema

```yaml
name:

description:

primary_goal:

experience_keywords:

emotion:

interaction_style:

scroll_behavior:

motion_pacing:

complexity:

common_primitives:

common_compositions:

visual_characteristics:

common_industries:

representative_websites:

modification_axes:

detection_signals:

reconstruction_priority:
```

---

# Archetype 1

## Apple Product Storytelling

```yaml
name:
Apple Product Storytelling

description:
Luxury product presentation focused on precision, clarity and controlled storytelling.

primary_goal:
Build desire while educating users about a product.

experience_keywords:
- Premium
- Cinematic
- Precise
- Elegant
- Minimal

emotion:
Confidence

interaction_style:
Passive
User scroll controls progression.

scroll_behavior:
Continuous Scroll Scrubbing

motion_pacing:
Slow
Intentional
Controlled

complexity:
High

common_primitives:
- Pinning
- Scroll Scrubbing
- Scale
- Opacity
- Perspective Motion

common_compositions:
- Cinematic Product Hero
- Product Feature Journey

visual_characteristics:
Large whitespace
Minimal typography
Product-first

common_industries:
Consumer Electronics
Automotive
Luxury

modification_axes:
Luxury ←→ Playful
Slow ←→ Fast
Minimal ←→ Rich

detection_signals:
Long pinned sections
Large scaling products
Camera-like movement

reconstruction_priority:
Highest
```

---

# Archetype 2

## Awwwards Storytelling Experience

```yaml
name:
Awwwards Storytelling

description:
Immersive web experiences that prioritize emotion, surprise and memorability over efficiency.

primary_goal:
Create delight and emotional engagement.

experience_keywords:
- Experimental
- Artistic
- Immersive
- Narrative
- Memorable

emotion:
Wonder

interaction_style:
Highly Interactive

scroll_behavior:
Narrative Chapters

motion_pacing:
Variable

complexity:
Very High

common_primitives:
- Pinning
- Parallax
- Mask Reveal
- Perspective Motion
- Image Sequence

common_compositions:
- Scrollytelling Narrative
- Layered Parallax Scene
- Chapter Transition

visual_characteristics:
Heavy motion
Layered scenes
Animated transitions

common_industries:
Creative Agencies
Studios
Portfolios

modification_axes:
Minimal ←→ Experimental
Linear ←→ Non-linear
Professional ←→ Artistic

detection_signals:
Scene changes
Large motion variety
Frequent scroll interactions

reconstruction_priority:
Highest
```

---

# Archetype 3

## Premium SaaS Landing Page

```yaml
name:
Premium SaaS

description:
Focused on communicating clarity, trust and professionalism while maintaining modern interactions.

primary_goal:
Increase conversions.

experience_keywords:
- Clean
- Fast
- Trustworthy
- Modern

emotion:
Confidence

interaction_style:
Light Interaction

scroll_behavior:
Viewport Driven

motion_pacing:
Fast

complexity:
Medium

common_primitives:
- Fade Reveal
- Translate Reveal
- Character Stagger
- Scale

common_compositions:
- Premium Hero Reveal
- Product Feature Journey

visual_characteristics:
Cards
Gradients
Dashboard imagery

common_industries:
Software
AI
Fintech
B2B

detection_signals:
Repeated reveal sections
Short animations
Limited pinning

reconstruction_priority:
High
```

---

# Archetype 4

## Editorial Narrative

```yaml
name:
Editorial Storytelling

description:
Reading-first experiences where motion enhances comprehension rather than spectacle.

primary_goal:
Guide readers through information.

emotion:
Curiosity

interaction_style:
Passive

scroll_behavior:
Linear

motion_pacing:
Moderate

common_primitives:
- Line Reveal
- Opacity
- Scroll Reveal

common_compositions:
- Editorial Headline Reveal
- Chapter Transition

visual_characteristics:
Typography-first
Large margins
Structured layouts
```

---

# Archetype 5

## Product Showcase

```yaml
name:
Interactive Product Showcase

description:
Focused on explaining features through guided interaction.

primary_goal:
Demonstrate capability.

emotion:
Excitement

interaction_style:
Semi Interactive

scroll_behavior:
Guided

motion_pacing:
Moderate

common_primitives:
- Scale
- Rotation
- Scroll Scrubbing

common_compositions:
- Product Feature Journey
- Device Showcase
```

---

# Archetype 6

## Interactive Playground

```yaml
name:
Interactive Playground

description:
Motion exists primarily for exploration and delight.

primary_goal:
Encourage interaction.

emotion:
Joy

interaction_style:
Highly Interactive

scroll_behavior:
Secondary

motion_pacing:
Fast

common_primitives:
- Magnetic Cursor
- Cursor Follower
- Hover Scale
- Rotation

common_compositions:
- Magnetic Interaction System
- Interactive Showcase Grid
```

---

# Archetype 7

## Portfolio Experience

```yaml
name:
Creative Portfolio

description:
Personal brand storytelling with emphasis on individuality.

primary_goal:
Show personality.

emotion:
Curiosity

interaction_style:
Interactive

common_primitives:
- Parallax
- Mask Reveal
- Character Stagger

common_compositions:
- Premium Hero
- Scrollytelling
```

---

# Archetype 8

## Luxury Brand Experience

```yaml
name:
Luxury Brand

description:
Communicate exclusivity through restrained motion and premium pacing.

primary_goal:
Increase perceived value.

emotion:
Prestige

interaction_style:
Passive

motion_pacing:
Very Slow

common_primitives:
- Opacity
- Scale
- Perspective Motion

common_compositions:
- Cinematic Hero
- Editorial Reveal
```

---

# Archetype Relationships

Experience Archetype

↓

contains

↓

Motion Compositions

↓

contains

↓

Motion Primitives

Example

Apple Product Storytelling

↓

Cinematic Product Hero

↓

Pinning

↓

Scroll Scrubbing

↓

Scale

↓

Opacity

---

# AI Usage

When a website is analyzed, the system should predict:

Primary Archetype

Example:

Apple Product Storytelling

Confidence:
94%

Secondary Archetype:

Premium SaaS

Confidence:
63%

The detected archetype constrains the search space for:

* Motion compositions
* Primitive detection
* Reconstruction strategies
* Code generation
* Style transfer

---

# Future Expansion

Target Size:

10–15 Core Archetypes

30–40 Specialized Archetypes

Examples of future additions:

* Fintech Dashboard
* Gaming Landing Page
* AI Startup
* Fashion Editorial
* Museum Experience
* Data Storytelling
* WebGL Experience
* E-commerce Luxury
* Automotive Showcase
* Developer Tool Landing Page

This file represents the highest semantic layer in the Motion Intelligence knowledge graph.
