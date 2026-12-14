# skill-writing

A skill for [Hermes Agent](https://hermes-agent.nousresearch.com/docs) that governs how the agent creates and edits skills. It keeps each skill short: the steps of one task and nothing else.

## What it does

- It tests every sentence of a skill. The sentence must be about the task, change what the agent does, and order an action or say when one applies.
- It gives each rule one home. Steps go in the main file, supporting material goes in a reference file, and rules about other tasks go elsewhere. An instruction that holds for one session stays out of every skill.
- It asks you before it settles a contradiction. It also asks before it removes or moves text, unless a new rule replaces that text or the text breaks a wording rule.
- In a background edit, where it cannot ask, it writes only what you stated as a standing rule and what the session observed, and it leaves open choices alone.
- It keeps the wording general, with no project names, no reasons and no sentence that gives the agent nothing to do.

## Install

```bash
git clone https://github.com/ComplexRobot/skill-writing-skill ~/.hermes/skills/skill-writing
```

## Use

- Ask the agent to create or change a skill. It loads this skill on its own.
- Run `/skill-writing` with nothing after it. The agent lists what the session taught, proposes a home for each item and asks you before it changes anything.
- Ask the agent to audit or restructure a whole skill. It lists the skill's topics and asks you which to keep, move to a separate file or remove.
