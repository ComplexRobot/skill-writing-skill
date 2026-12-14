---
name: skill-writing
description: "Use when creating or editing a skill. Keep only procedure."
---

# Creating and editing skills

Follow this for every change to a skill: a new skill, an edit the user asked for, and an edit made in the background with no user to ask.

## What the file is for

Write a skill file as the procedure for one recurring task. Do not use it to log what went wrong or what the user corrected. Test every sentence three ways:

1. It is about this task.
2. It changes behaviour: a capable agent would act differently without it.
3. It is written to be followed: each sentence orders one action or says when an order applies.

## Where a rule goes

- A step of the task's procedure goes into the main file, at the step where it is acted on. Each step says what happens, who does it, what ends it and what goes to the user.
- Material that helps with the task but is not a step goes into a reference file. The main file points to it with one line that says when to read it.
- A rule about another task goes into that task's skill.
- A fact that holds in every session, whatever the task or project, goes into memory.
- A rule or fact that holds for one project goes into that project's `AGENTS.md` when the user can be asked. A background edit leaves it out.
- An instruction or correction that holds for one session goes into a local file kept for that session.
- Anything else is left out.

## Making a change

1. Read the skill as it is now. Reload it when a write to it was staged since the last read.
2. Check that the skill, memory, the project's `AGENTS.md`, a tool description or another skill does not already state the rule.
3. When the new rule replaces an existing one, rewrite the existing one without asking. Never leave two rules that give different orders for the same case.
4. Make the smallest change that states the rule. Create a new skill only when no existing skill covers the task.
5. Fix an older sentence found during the edit that breaks a rule under "Rules for the text", without asking.
6. Save all changes to one skill in one `skill_manage` call.

## When a choice is open

A choice is open in three cases:

- The change would remove or move existing text, and steps 3 and 5 of "Making a change" do not cover it.
- Two rules contradict and both have real sides.
- A correction came without its reason.

When the user can be asked, ask through `clarify`. Put the explanation inside the question text and end with the question. Do not pick for them.

When the user cannot be asked, leave the open choice unwritten.

## In a background edit

In a background edit, write only what the user stated as a standing rule and what the session observed.

## Rules for the text

- Cut every rule for a case that has not mattered. Cut every sentence that follows from a rule that stays.
- Use no project-specific names. Replace a project, file, function, tool or language that holds for one project with the general term.
- Never attribute a rule to the user ("the user wants", "the user says", "this user prefers"). State it as a general rule, or drop it when it would not stand as one.
- Write each rule as one complete sentence that holds one instruction. Do not shorten it by dropping articles, verbs or subjects.
- Give no reason for a rule, not even as a clause inside its sentence.
- Before saving, ask of every sentence the change adds what the reader does because of it. Delete the sentence when the answer is nothing and it does not say when another order applies.
- Keep general delegation knowledge (model choice, effort levels, harness mechanics) out of a task's main file.

## When called with no request

When this skill is loaded as a command with nothing after it, review the current session.

1. List every instruction and correction of the session, every step of a loaded skill that was wrong or missing, and every procedure worked out that no skill covers.
2. Propose a home for each item by "Where a rule goes", where the session's local file and nowhere are among the homes. A procedure with no skill gets a new one only when the task will come up again.
3. Ask the user about all the items and their proposed homes in one `clarify` call.
4. Apply each item the user confirmed by the steps under "Making a change".
5. Report each change in one line. When the session taught nothing, say so and change nothing.

## References

- Read `references/restructuring-a-skill.md` when asked to audit, shorten, polish or restructure a whole skill.
