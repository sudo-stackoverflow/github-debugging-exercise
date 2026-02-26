# Task 1 Findings

## 1) Commit mixing unrelated changes
- Commit: 2ee27fa
- Message: "quick fix"
- Why problematic: mixes unrelated edits across README.md, config.txt, and notes.txt.

## 2) Commit that introduced incorrect content
- Commit: 4a0530f
- File: todo.txt
- What was incorrect: adds accidental line "This line should not be here - it was added by mistake."

## 3) Commit containing sensitive information
- Commit: f6cd227
- File: secrets.txt
- Why problematic: hardcoded API key committed to repo.
