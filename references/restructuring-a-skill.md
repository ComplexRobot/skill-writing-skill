# Restructuring a skill

Read this when asked to audit, shorten, polish or restructure a whole skill. It needs a user who can answer questions.

## Procedure

1. Back up the skill folder to a read-only copy outside the skills tree and record its hashes. Compare the hashes again before every later step. When the live file has changed, take a new backup and treat the current file as one file. Text added since the first backup goes into the same categories as everything else, and it gets its own category only when it fits none.
2. List the topics the skill covers, each in one sentence. Ask the user about every topic through `clarify`, five questions per call, with three choices: keep it in the main file, move it to a separate file that the main file points to, or remove it. Do this before any drafting. Never decide placement for the user and never file off-topic material into reference files unasked: moving it keeps it alive.
3. List the contradictions that have real sides. A contradiction is two rules that give different orders for the same case. Name that case in the question. Leave out a pair of rules that govern different situations, such as a general rule and another skill's rule for one step of its own procedure. Ask the user which side stands for each one through `clarify`, with the contradiction explained inside the question text. Do not propose a table of rulings for approval. Settle wording and placement without asking, in line with the answers.
4. Write the main file fresh from the procedure, using the old text as material. Do not carry old sentences forward one by one, and do not require that nothing is lost: a rule that every old line needs a destination produces a compressed copy of the old file.
5. Read every file of the draft in full, including the files that subagents wrote. Then show the result as a broad summary by topic. Give the full list of changes only when asked. Install through one `skill_manage` call after the go-ahead.

## Rules for the questions

- Write every `clarify` question in complete sentences and end it with the question.
- Use only terms the user has seen. Name a tool by what it does and where it lives, and define any word of your own before using it in a choice.
- When the user answers with a question, answer it from the source text, then ask the same decision again.
- When two of the user's answers conflict, describe the conflict and ask. Do not pick one.
- Check a description of a tool against its own documentation before putting it in a question.

## Pitfalls

- A word ceiling given to agents that rewrite old bullets yields dense sentences that carry several rules each. Brief the writer with the three tests and the topic list, and ask for a file that can be followed in one read.
- Parallel writers of one file each restate shared rules. Give one agent the main file and give reference files to others, and tell each which topics the others own.
- A subagent resumed after it finished does not see a steer sent while it was ending. Add late orders to the shared brief file as well, and have the next agent apply them to the files the finished agents wrote.
