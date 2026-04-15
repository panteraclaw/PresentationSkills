---
name: presentation-skills
description: Create beautiful, high-sense narrative web presentations using Reveal.js as the engine and Heerich as a signature visual accent. Best for decks that need strong structure, elegant pacing, editorial typography, subtle motion, and a memorable closing.
---

# Presentation Skills

Use this skill to design and build high-quality web presentations that feel intentional, polished, and narratively strong.

This skill is based on a presentation system refined in practice for Talent Land, where the presentation succeeded not just because it looked good, but because it had:
- a clear story arc
- strong visual hierarchy
- a consistent design language
- subtle animated background rhythm
- a signature generative accent using Heerich
- a memorable close with CTAs and QR-based follow-through

## Core Philosophy

This is **not** about decorating slides.

This is about building presentations with:
- narrative clarity
- pacing
- restraint
- consistency
- visual personality
- a strong finish
The beauty of the deck should emerge from:
1. the structure of the story
2. the hierarchy of information
3. the consistency of the system
4. the quality of the accent details

## Design Line

### Primary engine
- **Reveal.js**

### Signature visual accent
- **Heerich**
### Motion
- **GSAP**, subtle only

### Typography
Recommended style:
- headline font with editorial/modern personality
- mono font for labels, metadata, numbering, technical cues

Reference pair used successfully:
- **Space Grotesk**
- **Space Mono**

## Narrative Structure Template

Use this default sequence unless there is a strong reason to change it:
1. **Cover**
2. **What is it**
3. **Why it matters**
4. **Stats / scale / market / proof**
5. **Central theme**
6. **Development**
7. **Recommendations / takeaways**
8. **Conclusion**
9. **QRs + calls to action**

This structure is important.  
It creates a reliable rhythm:
- orientation
- relevance
- legitimacy
- depth
- action

## Slide-by-Slide Intent

### 1. Cover
Purpose:
- establish tone
- create intrigue
- position the talk clearly

Must include:
- event or context
- title
- speaker identity
- subtle hint of what is coming

### 2. What is it
Purpose:
- define the object clearly
- remove ambiguity early

Rule:
- do not overload
- make the concept legible in plain language

### 3. Why it matters
Purpose:
- justify attention
- connect to urgency, opportunity, or stakes

Rule:
- move from definition to consequence

### 4. Stats
Purpose:
- create weight
- show scale
- validate importance

Rule:
- use only statistics that sharpen the argument
- do not flood the slide
### 5. Central theme
Purpose:
- name the core frame of the talk

This is the slide that tells the audience:
- what lens to use
- what the rest of the talk is really about

### 6. Development
Purpose:
- expand the idea in structured parts
- show the actual meat of the talk

This section can include:
- frameworks
- comparisons
- process
- examples
- categories
- paths
- mechanisms

### 7. Recommendations
Purpose:
- convert insight into action
- make the talk useful

This is where the audience should feel:
- “I know what to do next”
### 8. Conclusion
Purpose:
- compress meaning
- deliver emotional and strategic closure

Rule:
- do not simply repeat earlier slides
- synthesize

### 9. QRs + calls to action
Purpose:
- extend the life of the presentation
- make the audience act immediately

Important:
QRs worked well as a final engagement mechanism, but **do not depend on automatic QR generation libraries inside the deck** unless they are verified stable.  
It is valid, and often better, to generate QRs manually as assets and insert them as images.

## Visual System Rules

### 1. One idea per slide
Do not make slides carry multiple arguments at once.

### 2. Strong hierarchy
Every slide should have:
- eyebrow / kicker / label
- title
- supporting content
- optional metadata
### 3. Editorial spacing
Whitespace is part of the design.  
Do not compress.

### 4. Minimal color system
Use a tight palette with:
- one main accent
- one or two secondary accents
- warm background or restrained neutral
- readable foreground

### 5. Components, not chaos
Build reusable slide components:
- cards
- stat pills
- process lists
- quote blocks
- QR blocks
- section wrappers

### 6. Motion with restraint
Animation should support rhythm, not become the show.

### 7. Signature accent, not visual noise
Heerich should act as:
- identity
- texture
- accent
- signal
Not as the main content.

## Heerich Usage Guidelines

Heerich should be used as a **visual accent system**.

Recommended usage:
- one accent area per slide
- fixed position or predictable placement
- variations by slide index
- coherent color family
- generated voxel/isometric/cubist forms
- not too large
- not too loud
Good use cases:
- lower-right or corner accent
- thematic shift markers
- subtle sculptural identity layer

Bad use cases:
- replacing content
- overwhelming the layout
- competing with text hierarchy

## Reveal.js Usage Guidelines

Use Reveal.js for:
- slide routing
- navigation
- progress
- structure
- sizing
- flow

Do not rely on default themes as final design.

Instead:
- create a custom visual system in CSS
- control layout manually
- treat Reveal.js as the engine, not the aesthetic

## Recommended Technical Stack

- Reveal.js
- Heerich
- GSAP
- custom CSS
- Google Fonts or self-hosted editorial fonts
- static image assets for QRs if needed

Optional:
- SVG assets
- custom icons
- subtle grid or generative background layer

Avoid unnecessary framework complexity unless the deck truly needs it.

## Suggested File Structure
text
presentation/
├── index.html
├── vendor/
│ └── heerich.umd.js
├── assets/
│ ├── images/
│ ├── qr/
│ └── icons/
├── styles/
│ └── optional if split from index
└── README.md
## Recommended CSS Architecture

At minimum, define:
- root color tokens
- typography scale
- spacing rules
- slide wrapper
- eyebrow
- titles
- card system
- process/list system
- QR block
- quote block
- accent container
- background grid

The deck should feel like a **design system**, not a pile of slide-specific hacks.
## Suggested Slide Components

### Slide wrapper
A flexible container with consistent padding and vertical rhythm.

### Eyebrow
Small uppercase label with thin line or subtle marker.

### Cover block
Large title, strong spacing, event context, speaker info.

### Stat block
Compact, punchy number + short label.
### Process block
Sequential list with arrows or indexed bullets.

### Path cards
Three or more conceptual routes, each in its own card.

### Quote block
Large, elegant quotation with attribution.

### QR block
Final slide CTA blocks with clear action labels.

## Workflow

### Step 1. Build the narrative first
Before coding, answer:
- what is the talk really about?
- what should people remember?
- what should they do next?

### Step 2. Outline the deck
Map the 9-part sequence:
1. cover
2. what is it
3. why it matters
4. stats
5. theme
6. development
7. recommendations
8. conclusion
9. CTA/QRs

### Step 3. Design the visual system
Choose:
- palette
- type
- spacing
- component styles
- accent strategy

### Step 4. Implement the skeleton
Build:
- base HTML
- Reveal setup
- CSS system
- empty slide structure

### Step 5. Add Heerich accent logic
Use Heerich for slide-aware accent rendering.

### Step 6. Add motion
Use GSAP lightly for:
- background transitions
- pattern shifts
- subtle stage changes

### Step 7. Add real content
Only after the system is stable.

### Step 8. Polish
Check:
- line breaks
- headline rhythm
- spacing consistency
- alignment
- visual noise
- pacing of slide sequence

### Step 9. Close strong
The final slide should create action, not just end.

## What to Avoid

- too much text per slide
- decorative overload
- random colors
- inconsistent typography
- giant animations
- weak closing
- slides that explain too many things at once
- using Heerich as spectacle instead of signature

## Quality Checklist

Before considering a presentation finished, verify:

### Narrative
- Is the arc clear?
- Does each slide have a job?
- Is the central theme visible?
### Visual
- Is the hierarchy obvious?
- Is spacing consistent?
- Does the deck feel coherent?

### Motion
- Is animation subtle?
- Does movement support rhythm?

### Accent
- Does Heerich add identity without distraction?

### Closing
- Does the last slide create a next step?
- Are QRs or CTAs readable and actionable?

## Success Definition

A successful presentation built with this skill should feel:
- clean
- intelligent
- modern
- memorable
- intentional
- narratively strong

It should not feel:
- generic
- crowded
- template-y
- overanimated
- corporate by default
- visually confused

## Short Summary

Use this skill when you want a presentation that combines:

- **Reveal.js** for structure
- **Heerich** for signature visual accent
- **strong narrative logic**
- **editorial typography**
- **subtle motion**
- **a polished system of reusable slide patterns**
The goal is not just a deck that looks nice.

The goal is a deck that **thinks clearly, feels premium, and lands with force**.