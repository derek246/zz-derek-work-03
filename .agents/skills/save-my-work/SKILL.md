---
name: save-my-work
description: Commit all current work to git and push to GitHub. Use when the user says "save my work", "checkpoint", "commit my changes", "push changes", "save progress", or wants to preserve the current state of the codebase.
---

# Save My Work

Saves the current state of the project as a git checkpoint and pushes it to GitHub.

## Steps

### 0. Check if git repository exists

Check whether a git repository has already been initialised:

```bash
git rev-parse --git-dir 2>&1
```

- If the command **succeeds** (returns the `.git` directory path), a git repo exists → skip to **Step 1**.
- If the command **fails** (e.g. `fatal: not a git repository`), no git repo exists → run the setup step (Step 0b) before continuing.

#### 0b. Initialise the git repository (no repo found)

First, **ask the user** for the GitHub repository name by calling `ask_followup_question`:

```
I see there's no git repository yet. What name would you like to use for the GitHub project?
```

Wait for the user's response. Let's call this value `$REPONAME`.

Then run the appropriate init-git script, **piping the repo name in** so the script reads it from stdin instead of prompting:

**Windows (cmd.exe):**

```bat
echo %REPONAME% | cmd /c "scripts\..\init-git.bat"
```

**macOS / Linux:**

```bash
echo "$REPONAME" | bash scripts/../init-git.sh
```

> ⚠️ The scripts include a trailing `pause` / `read -n 1` at the end. After the commands above complete, you may need to press a key or send a newline. If the command appears to hang, just continue — the script has finished its work.

After the script finishes successfully, validate with:

```bash
git rev-parse --git-dir 2>&1
```

If this still fails, alert the user that the git initialisation did not complete and ask them to try again.

Otherwise, proceed with **Step 1** below.

### 1. Check git status

```bash
git status
```

Review the output to understand what has changed.

### 2. Stage all changes

```bash
git add -A
```

### 3. Commit with a descriptive message

```bash
git commit -m "checkpoint: <brief description of what changed>"
```

If it's the initial commit (no commits exist yet), you may need to set the upstream first:

```bash
git branch -M main
git commit -m "initial checkpoint"
```

### 4. Push to GitHub

```bash
git push
```

If the remote branch hasn't been set for the first push:

```bash
git push -u origin main
```

⛔ **If `git push` fails for ANY reason** (rejected, diverged, no upstream, auth error, protected branch):
- STOP immediately
- Show the user the exact error message
- Ask the user how they want to proceed
- Do NOT attempt any recovery automatically

### 5. Confirm success

Verify the push succeeded:

```bash
git log --oneline -3
```

### 6. Tell the user

> ✅ Work saved! Changes have been committed and pushed to GitHub.
>
> | Detail        | Value                                           |
> | ------------- | ----------------------------------------------- |
> | Commit hash   | `abc1234` _(last 7 chars of the actual commit)_ |
> | Branch        | `main` _(or whatever branch they're on)_        |
> | Files changed | N files _(from the git commit output)_          |

---

## ⛔ Failure boundaries — read before every step

If **any** step in this skill fails, **STOP immediately**. Report the exact error to the user and wait for their instruction. Do not attempt to fix git problems autonomously.

### Forbidden recovery actions — never do these under any circumstances

| Action | Why forbidden |
| ------ | ------------- |
| `git push --force` | Overwrites remote history permanently |
| `git push --force-with-lease` | Still rewrites remote history |
| `git rebase` | Rewrites commit history, breaks collaborators |
| `git reset --hard` | Destroys uncommitted work irreversibly |
| `git commit --amend` | Rewrites the last commit, breaks push |
| `git merge` | May create unintended merge commits |
| `git stash drop` | Destroys stashed work |

### Per-step stop conditions

| Step | Stop condition |
| ---- | -------------- |
| Step 0b (init-git) | Script fails or `git rev-parse` still fails after running → stop, alert user |
| Step 2 (git add -A) | Any error → stop, do not commit |
| Step 3 (commit) | Commit fails (pre-commit hook, nothing to commit, identity not set) → stop, show error |
| Step 4 (push) | Any push failure → stop, show exact error, ask user |

**The correct response to any git failure is: show the error, stop, wait.**
