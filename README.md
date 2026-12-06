# skill-writing

A skill for [Hermes Agent](https://hermes-agent.nousresearch.com/docs) that governs how the agent creates and edits skills. It keeps each skill short: the steps of one task and nothing else.

## What it does

- It tests every sentence of a skill. The sentence must be about the task, change what the agent does, and be something the agent can follow.
- It gives each rule one home. Steps go in the main file, supporting material goes in a reference file, and rules about other tasks go elsewhere.
- It asks you before it removes text, moves text or settles a contradiction.
- In a background edit, where it cannot ask, it writes only what the session settled and leaves open choices alone.
- It keeps the wording general, with no project names and no stories of past incidents.

## Install

```bash
git clone https://github.com/ComplexRobot/skill-writing-skill ~/.hermes/skills/skill-writing
```

## Use

- Ask the agent to create or change a skill. It loads this skill on its own.
- Run `/skill-writing` with nothing after it. The agent reviews the current session and updates your skills with what it learned.
- Ask the agent to audit or restructure a whole skill. It lists the skill's topics and asks you which to keep, move to a separate file or remove.

## License

[MIT-0](LICENSE)
