# Restructuring a skill

Read this when asked to audit, shorten, polish or restructure a whole skill. Run it only when the user can answer questions.

## Procedure

1. Back up the skill folder to a read-only copy outside the skills tree and record its hashes. Compare the hashes again before every later step. When the live file has changed, take a new backup and sort the added text into the existing topics.
2. List the topics the skill covers, each in one sentence. Ask the user about every topic through `clarify` before any drafting. Offer three choices: keep it in the main file, move it to a separate file that the main file points to, or remove it. Never choose a topic's file for the user. Never move off-topic material into a reference file unasked.
3. List the contradictions that have real sides. A contradiction is two rules that give different orders for the same case. Name that case in the question. Leave out a pair of rules that govern different situations, such as a general rule and another skill's rule for one step of its own procedure. Ask the user which side stands for each one through `clarify`. Do not propose a table of rulings for approval. Settle the wording and the order of the text within a file without asking, in line with the answers.
4. Write the main file fresh from the procedure, using the old text as material. Do not carry old sentences forward one by one. Do not require that every old line gets a destination. Give no word ceiling to an agent that rewrites a skill.
5. Read every file of the draft in full, including the files that subagents wrote. Show the result as a broad summary by topic. Give the full list of changes only when asked. Install through one `skill_manage` call after the go-ahead.

## Rules for the questions

- Write every `clarify` question in complete sentences.
- Use only terms the user has seen. Name a tool by what it does and where it lives. Define any word of your own before using it in a choice.
- When the user answers with a question, answer it from the source text, then ask the same decision again.
- When two of the user's answers conflict, describe the conflict and ask.
- Check a description of a tool against its own documentation before putting it in a question.
