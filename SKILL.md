---
name: skill-writing
description: "Use when creating or editing a skill. Keep only procedure."
---

# Creating and editing skills

Follow this for every change to a skill: a new skill, an edit the user asked for, and an edit made in the background with no user to ask.

## What the file is for

A skill file is the procedure for one recurring task, loaded only when that task comes up. Do not use it to log what went wrong or what the user corrected. Test every sentence three ways:

1. It is about this task. The main file holds the task's steps in order: what happens, who does it, what ends each step and what goes to the user.
2. It changes behaviour. A capable agent would act differently without it. Leave out what an agent does unprompted and what a tool description, memory, the project's `AGENTS.md` or another skill already states.
3. It is written to be followed: a short instruction, with a reason only where the reason is not obvious.

## Where a rule goes

- A step of the task's procedure goes into the main file, at the step where it is acted on.
- Material that helps with the task but is not a step goes into a reference file. The main file points to it with one line that says when to read it.
- A rule about another task goes into that task's skill.
- A fact that holds in every session, whatever the task or project, goes into memory.
- A rule or fact that holds for one project goes into that project's `AGENTS.md`.
- Anything else is left out.

## Making a change

1. Read the skill as it is now. Reload it when a write to it was staged since the last read.
2. Check that the skill, memory, the project's `AGENTS.md` or another skill does not already state the rule.
3. When the new rule replaces an existing one, rewrite the existing one. Never leave two rules that give different orders for the same case.
4. Make the smallest change that states the rule. Create a new skill only when no existing skill covers the task.
5. Save all changes to one skill in one `skill_manage` call.

## When a choice is open

A choice is open when the change would remove or move existing text, when two rules contradict and both have real sides, or when a correction came without its reason.

- When the user can be asked, ask through `clarify`. Put the explanation inside the question text and end with the question. Do not pick for them.
- When the user cannot be asked, as in a background edit, write only what the session settled: an instruction that was given, a correction that was made, a fact that was observed. Do not remove or move existing text, do not pick a side of a contradiction, and do not write a guessed reason as a rule. Leave an open choice unwritten.

## Rules for the text

- Apply YAGNI: cut anything obvious, anything that follows from a rule that stays, and any rule for a case that has not mattered.
- Use no project-specific names. Replace a project, file, function, tool or language that holds for one project with the general term. Move a rule that holds only for that project to the project's `AGENTS.md`.
- Never attribute a rule to the user ("the user wants", "the user says", "this user prefers"). State it as a general rule, or drop it when it would not stand as one.
- Tell no story of past incidents.
- State the rule and stop. Do not follow it with a sentence about what goes wrong when it is broken.
- Write complete sentences that are also concise. One instruction per sentence. Do not shorten by dropping articles, verbs or subjects, and do not join three rules with commas.
- Keep general delegation knowledge (model choice, effort levels, harness mechanics) out of a task's main file. It is not that task's procedure.

## When called with no request

When this skill is loaded as a command with nothing after it, review the current session for what the skills should learn from it.

1. Collect what the session settled: corrections, instructions about how a kind of task is done, steps in a loaded skill that were wrong or missing, and any procedure worked out that no skill covers.
2. Give each item a home. A lesson about a task goes into the skill that was used for that task. A procedure with no skill gets a new one only when the task will come up again.
3. Apply each item by the steps under "Making a change". The user is present, so ask about every open choice.
4. Report each change in one line. When the session taught nothing, say so and change nothing.

## References

- Read `references/restructuring-a-skill.md` when asked to audit, shorten, polish or restructure a whole skill.
