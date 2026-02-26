# Project Documentation

This is a simple project with documentation files.

## Files

- notes.txt - Project notes
- todo.txt - Task list

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed


# Git Debugging Exercise – Final Submission

## Task 1 – Inspect the History

I analyzed the repository history using:

- `git log --oneline --all --graph`
- `git log --stat`
- `git show <commit-hash>`

### Findings

1. **Mixed Commit**
    - Original Commit: `2ee27fa`
    - Message: `"quick fix"`
    - Issue: Contained unrelated changes across multiple files.

2. **Incorrect Content Commit**
    - Commit: `4a0530f`
    - File: `todo.txt`
    - Issue: Introduced unintended content.

3. **Sensitive Information Commit**
    - Commit: `f6cd227`
    - File: `secrets.txt`
    - Issue: Hardcoded API key was committed.

These findings were documented in `TASK1_FINDINGS.md`.

---

## Task 2 – Split the Mixed Commit

I used interactive rebase:

```bash
git rebase -i <parent_of_2ee27fa>
```

I marked the commit as `edit`, then executed:

```bash
git reset HEAD^
```

I split the changes into logical commits:

- `docs: update README features section`
- `feat: add configuration file`
- `docs: update project notes`

The original `quick fix` commit (`2ee27fa`) no longer exists in the final history.

---

## Task 3 – Safe Undo Using Revert

To undo incorrect changes in `todo.txt`, I used:

```bash
git revert 4a0530f
```

Revert was chosen instead of reset to preserve shared history and maintain auditability.

---

## Task 4 – Merge Conflict Resolution

I rebased `feature/login` onto the cleaned `main`, then merged it:

```bash
git checkout feature/login
git rebase main
git checkout main
git merge feature/login
```

A conflict in `notes.txt` was manually resolved by preserving valid content from both branches.

---

## Task 5 – Secret Removal

I removed the hardcoded API key from the working tree and committed:

```bash
git commit -m "security: remove hardcoded API key"
```

Before pushing, GitHub push protection detected the secret in history.  
Since the repository had not been publicly shared yet, I removed the file from all history using:

```bash
git filter-repo --path secrets.txt --invert-paths
```

This ensured no secrets exist in any commit.

---

## Task 6 – Rebase vs Merge

To synchronize `feature/login` with `main`, I used rebase:

```bash
git checkout feature/login
git rebase main
```

Rebase was chosen to create a clean, linear history without unnecessary merge commits.

---

## Task 7 – Lost Commit Recovery (Reflog Demonstration)

### Step 1 – Create a Temporary Commit

```bash
git checkout -b task7-recovery-demo
echo "Task 7 recovery demo line" >> auth-notes.txt
git add auth-notes.txt
git commit -m "feat: task 7 demo commit"
```

Temporary Commit Hash:
`1ad65ad`

### Step 2 – Simulate Accidental Deletion

```bash
git reset --hard HEAD~1
```

### Step 3 – Recover Using Reflog

```bash
git reflog
```

Recovered Commit Hash:
`1ad65ad`

Restore:

```bash
git checkout -b recovered-lost-commit 1ad65ad
```

This demonstrates understanding that commits remain recoverable via `reflog` even after destructive operations.

---

## How to Avoid These Issues on a Team

- Keep commits small and single-purpose
- Use conventional commit messages
- Protect main from force pushes
- Enforce pull request reviews
- Use secret scanning tools
- Store secrets outside the repository

---

## Conclusion

This submission demonstrates:

- Clean commit structuring
- Safe history correction using revert
- Proper rebase workflow
- Secure secret handling
- Merge conflict resolution
- Lost commit recovery using reflog

All branches (`main` and `feature/login`) are clean and free of legacy commits such as "quick fix".

