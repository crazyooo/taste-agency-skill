# Taste Agency

Taste Agency is a Codex skill for judging whether an idea, project, content topic, product direction, learning path, or career move is worth doing for the user's current context, then turning that judgment into a visible next action.

Core principle:

> Context decides whether this matters now. Taste defines what good means. Reality prevents self-deception. Agency creates the next artifact. Loop turns action into better judgment.

## What It Does

The skill runs a decision through five gates:

1. **Context Gate**: Does this fit the user's current main line, stage, assets, constraints, and recurring traps?
2. **Taste Gate**: Is this worth doing, and what would good look like?
3. **Reality Gate**: Is the user seeing reality, or protecting a nice story?
4. **Agency Gate**: What is the next visible action?
5. **Loop Gate**: How will action create feedback and improve judgment?

## When To Use

Use it when you are:

- Choosing between attractive options
- Deciding whether to start, stop, narrow, continue, or ship something
- Testing whether an idea is real or just appealing
- Turning a strong opinion into a reusable workflow
- Diagnosing why you collect tools, notes, or inspiration without output

## Install

Copy the `skill/` folder into your Codex skills directory and rename it to `taste-agency` if needed:

```bash
cp -R skill ~/.codex/skills/taste-agency
```

Then start a new Codex session so the skill metadata is reloaded.

## Example Prompt

```text
Use Taste Agency to evaluate whether I should start this product idea now.

Context:
- Current main line: building a focused product for a specific user group
- Current stage: validating the problem before building a full version
- Existing assets: research notes, a rough prototype, and early user conversations
- Current shortfall: weak evidence that users will change behavior
- Real constraints: limited time and unclear distribution
- Recurring trap: adding features before validating demand
```

## Files

- `skill/SKILL.md`: skill instructions
- `skill/references/thought-sources.md`: source ideas and intellectual grounding
- `skill/agents/openai.yaml`: UI metadata

## Notes

This skill is a decision aid, not a replacement for domain-specific legal, medical, financial, or safety advice.
