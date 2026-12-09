---
layout: page
title: "Git: Removing Locally Deleted Remote Branches"
description: Learn how to identify and remove local Git branches that have been deleted from GitHub using git fetch --prune, git branch -vv, and Windows PowerShell commands.
keywords: Git, Git branches, delete local branches, remove deleted remote branches, git fetch prune, git branch cleanup, git branch gone, GitHub branch management, Git PowerShell commands, Git tutorial
---

## **1. Introduction**

When working with Git and GitHub, developers often create multiple branches for different features, bug fixes, and development tasks.

Sometimes, a branch is deleted from the remote repository (GitHub), but its local copy still exists on the computer.

Git provides commands to identify and remove these outdated local branches.

**Learning objectives**

After completing this lesson, students will be able to:

- Understand local and remote branches.
- Identify branches deleted from a remote repository.
- Fetch and prune remote-tracking branches.
- Remove outdated local branches.
- Perform branch cleanup using Windows PowerShell.

## **2. Understanding Local and Remote Branches**

Git maintains different types of branches.

| Branch type            | Description                                                 |
| ---------------------- | ----------------------------------------------------------- |
| Local branch           | A branch stored on your computer.                           |
| Remote branch          | A branch available in the remote repository.                |
| Remote-tracking branch | A local reference that tracks the state of a remote branch. |

**Example:**

Suppose your GitHub repository contains these branches:

```bash
main
develop
feature-login
feature-payment
```

You also have local copies of these branches.

If someone deletes `feature-login` from GitHub, its local branch may still exist on your computer.

You need to synchronize and clean up your local repository.

## **3. Step 1: Fetch and Prune Remote Branches**

Execute:

```bash
git fetch --prune
```

**Explanation:**

- `git fetch`: Retrieves updates from the remote repository.
- `--prune`: Removes remote-tracking references for branches that no longer exist on the remote.

**Example:**

Before pruning:

```bash
origin/main
origin/develop
origin/feature-login
origin/feature-payment
```

After `feature-login` is deleted remotely and you run `git fetch --prune`:

```bash
origin/main
origin/develop
origin/feature-payment
```

**Important:** This command removes outdated remote-tracking references, not the corresponding local branches.

## **4. Step 2: Identify Locally Stored Deleted Branches**

Execute:

```bash
git branch -vv
```

This command displays local branches with their latest commit and upstream tracking information.

**Example output:**

```
* main             abc123 [origin/main] Initial commit
  develop          def456 [origin/develop] Development updates
  feature-login    ghi789 [origin/feature-login: gone] Login feature
  feature-payment  jkl012 [origin/feature-payment] Payment feature
```

Notice:

```bash
[origin/feature-login: gone]
```

The `gone` status indicates that the tracked remote branch no longer exists.

## **5. Step 3: Remove Deleted Local Branches in Windows PowerShell**

Windows PowerShell does not include Unix commands such as `grep` and `awk` by default.

Use the following PowerShell command:

```bash
git branch -vv | Select-String ': gone\]' | ForEach-Object {
    $branch = ($_ -split '\s+')[1]
    git branch -D $branch
}
```

**Explanation of commands:**

| Command          | Purpose                                         |
| ---------------- | ----------------------------------------------- |
| `git branch -vv` | Lists local branches with tracking information. |
| `Select-String`  | Finds lines containing `: gone]`.               |
| `ForEach-Object` | Processes each matching branch.                 |
| `-split '\s+'`   | Splits the output into separate fields.         |
| `git branch -D`  | Force deletes the selected local branch.        |

**Important:** This command deletes only branches identified as having a missing upstream. It does not delete your current branch.

## **6. Step 4: Verify Remaining Local Branches**

Execute:

```bash
git branch
```

Example output:

```
* main
  develop
  feature-payment
```

The outdated `feature-login` branch has now been removed.

## **7. Difference Between Git Branch Deletion Commands**

Git provides two commands for deleting local branches.

| Command                     | Description                                             |
| --------------------------- | ------------------------------------------------------- |
| `git branch -d branch-name` | Deletes a branch only if it has been merged.            |
| `git branch -D branch-name` | Force deletes a branch, even if it has not been merged. |

**Recommendation:** Prefer `-d` when possible because it protects unmerged work. Use `-D` only when you are sure the branch is no longer needed.

## **8. Complete Workflow for Windows PowerShell**

Use the following commands in sequence:

**Step 1: Fetch and prune**

```bash
git fetch --prune
```

**Step 2: Identify deleted remote branches**

```bash
git branch -vv
```

**Step 3: Remove outdated local branches**

```bash
git branch -vv | Select-String ': gone\]' | ForEach-Object {
    $branch = ($_ -split '\s+')[1]
    git branch -D $branch
}
```

**Step 4: Verify**

```bash
git branch
```

## **9. Practice Exercises**

1. Create a local Git branch named `feature-test`.
2. Push the branch to GitHub.
3. Delete `feature-test` from GitHub.
4. Run `git fetch --prune`.
5. Execute `git branch -vv`.
6. Identify the branch marked as `gone`.
7. Remove the outdated local branch using PowerShell.
8. Verify the remaining local branches.

## **10. Key Takeaways**

- `git fetch --prune` removes outdated remote-tracking references.
- `git branch -vv` displays local branches and their upstream status.
- `: gone]` identifies a missing remote upstream.
- PowerShell uses `Select-String` instead of `grep`.
- `ForEach-Object` processes matching branches.
- `git branch -D` force deletes a local branch.
- Always check for unmerged work before deleting branches.

## **Further Reading**

1. [Git Documentation – git fetch](https://git-scm.com/docs/git-fetch).
2. [Git Documentation – git branch](https://git-scm.com/docs/git-branch).
3. [Microsoft Learn – Select-String](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string).
4. [Microsoft Learn – ForEach-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object).

**Practical tip:** Run `git fetch --prune` regularly to keep your local Git repository synchronized with the remote repository and avoid unnecessary outdated branch references.