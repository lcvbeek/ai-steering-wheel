![The AI Steering Wheel visual by Hilary Gridley](https://substackcdn.com/image/fetch/$s_!ziLf!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71b3a068-6d12-4c69-8d4b-81bc35930f87_2214x1212.png)

# AI Steering Wheel

A Claude skill that pushes you toward more specific, actionable direction by applying the Steering Wheel framework when you use vague descriptors like "make it better" or "more engaging."
Based on [Hilary Gridley's AI Steering Wheel](https://hils.substack.com/p/a-feelings-wheel-but-for-robots).

## What It Does

When you ask Claude to improve or modify content with low-granularity language, this skill:

- **Identifies vague requests** - Detects generic terms like "better," "engaging," "improve," "enhance"
- **Provides targeted options** - Offers 2-3 specific alternatives from the Steering Wheel framework
- **Proceeds with context** - When intent is clear, proceeds but mentions which attribute it's optimizing for
- **Trains better prompting** - Helps you develop the habit of more precise direction

## The Steering Wheel Framework

Six dimensions for precise creative direction:

| Dimension | Spectrum | Examples |
|-----------|----------|----------|
| **Originality** | Novel ↔ Proven | Creative, Innovative vs. Standard, Reliable |
| **Grounding** | Concrete ↔ Abstract | Specific, Tactical vs. Conceptual, Strategic |
| **Risk** | Bold ↔ Safe | Aggressive, Experimental vs. Conservative, Validated |
| **Scope** | Focused ↔ Expansive | Narrow, Constrained vs. Broad, Comprehensive |
| **Style** | Clear ↔ Compelling | Simple, Direct vs. Persuasive, Engaging |
| **Certainty** | Definitive ↔ Exploratory | Confident, Decisive vs. Tentative, Questioning |

Each dimension contains 60+ specific attributes with use-case descriptions. See the [visual diagram](references/steering-wheel-diagram.png) or [full hierarchy](references/ai-wheel-hierarchy.json).

## Installation

1. Download `steering-wheel-director.skill`
2. Open Claude.ai → Settings → Skills
3. Click "Add Skill" and upload the file
4. The skill will automatically trigger when you use vague language

## Usage Examples

### Before
```
User: "Make this paragraph better"
Claude: [proceeds with generic improvements]
```

### After (Ambiguous Intent)
```
User: "Make this paragraph better"
Claude: "What aspect should I improve? Do you want it more:
- Compelling (persuasive, engaging, punchy)?
- Clear (simple, direct, minimal)?
- Concrete (specific, tactical, with examples)?"
```

### After (Clear Intent)
```
User: "Make this paragraph more engaging for social media"
Claude: "I'll make this more captivating and snappy [Style → Compelling]. 
Here's the revision: ..."
```

## When It Applies

✅ **Triggers on:**
- Text editing and revision requests
- Design and visual feedback
- Presentation improvements
- Content enhancement requests
- Ambiguous qualitative direction

❌ **Does NOT trigger on:**
- Specific technical requests ("change color to #FF0000")
- Clear, unambiguous instructions
- Bug fixes and error corrections

## Customization

The skill uses **Option B** by default (proceed with assumption, push back when ambiguous). To make it more aggressive:

1. Extract the skill folder from the .skill file (it's a zip)
2. Edit `SKILL.md` to use **Option A** (always push back)
3. Repackage: `python3 package_skill.py steering-wheel-director`

## Credits

Framework source: [WriterBuilder Steering Wheel](https://www.writerbuilder.com/steeringwheel)

## License

MIT License - See LICENSE file for details

## Contributing

Issues and PRs welcome. When contributing:
- Test changes against real-world vague prompts
- Maintain the balance between helpful and pedantic
- Keep the JSON hierarchy synchronized with any SKILL.md changes
