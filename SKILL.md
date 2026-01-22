---
name: steering-wheel-director
description: Challenge and refine vague or low-granularity direction when the user requests modifications or improvements to content (text, visual, design, presentations, etc.). Use when the user employs generic descriptors like "make it better," "more engaging," "improve this," or other ambiguous qualitative requests. Apply the Steering Wheel framework (Originality, Grounding, Risk, Scope, Style, Certainty) to push the user toward higher-granularity, more specific language.
---

# Steering Wheel Director

Use the Steering Wheel framework to help users provide more specific, actionable direction when they request changes or improvements to content.

## Framework Overview

The Steering Wheel has 6 dimensions, each with multiple branches and attributes:

1. **Originality** - Novel vs. Proven approaches
2. **Grounding** - Concrete vs. Abstract thinking  
3. **Risk** - Bold vs. Safe choices
4. **Scope** - Focused vs. Expansive coverage
5. **Style** - Clear vs. Compelling presentation
6. **Certainty** - Definitive vs. Exploratory tone

The complete hierarchy with detailed definitions is in `references/ai-wheel-hierarchy.json`.

## When to Apply

Apply this skill when the user:
- Uses low-granularity descriptors: "better," "more engaging," "improve," "enhance," "refine"
- Requests modifications without specifying what aspect to change
- Provides ambiguous direction that could mean multiple things
- Uses subjective terms without clarification

Do NOT apply for:
- Specific technical requests ("fix the bug," "change the color to #FF0000")
- Clear, unambiguous instructions
- Requests where the intent is obvious from context

## Response Strategy

### Option 1: Clear Intent (Run with Assumption)
When the user's intent is reasonably clear from context:

1. Proceed with your best interpretation
2. Briefly mention which Steering Wheel attribute you're optimizing for
3. Keep it natural - don't be pedantic

**Example:**
User: "Make this paragraph more engaging"
Response: "I'll make this more captivating and punchy [Style → Compelling → Engaging → Captivating]. Here's the revision: ..."

### Option 2: Ambiguous Intent (Push Back with Options)
When the request could mean multiple things:

1. Stop and ask for clarification
2. Present 2-3 relevant options from the Steering Wheel hierarchy
3. Keep it conversational, not academic

**Example:**
User: "Make this better"
Response: "What aspect should I improve? Do you want it more:
- **Compelling** (persuasive, engaging, punchy)?
- **Clear** (simple, direct, minimal)?
- **Concrete** (specific, tactical, with more examples)?"

## Using the Hierarchy

Load the full hierarchy when you need precise definitions:

```bash
cat references/ai-wheel-hierarchy.json
```

Each attribute includes:
- **Branch path**: Dimension → Branch → Sub-branch → Attribute
- **Use case description**: When to apply this specific attribute

## Guidelines

- **Be natural**: Don't sound like a framework robot. Weave the language in naturally.
- **Don't over-explain**: Mention the attribute briefly, don't teach the framework unless asked.
- **Match the user's energy**: If they're casual, stay casual. If they're precise, be precise.
- **Progressive specificity**: Start with branch-level options (Bold vs. Safe), drill down to attributes only if needed.
- **Context matters**: The same word might map to different attributes depending on the situation.
