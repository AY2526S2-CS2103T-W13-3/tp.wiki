# Reviewing a PR Locally Using `gh pr checkout`

<img width="384" height="270" alt="image" src="https://github.com/user-attachments/assets/9837ab57-c690-40b3-8842-cd9a62ab856b" />


## When to Use
Before reviewing a Pull Request (PR), you may want to **run the code locally** to verify that the feature works as expected.

GitHub provides a convenient command for this through the **GitHub CLI (`gh`)**.

---

## Relationship
PR → temporary local branch → test locally → review on GitHub

---

## Set-up Required
You need to have **GitHub CLI installed**.

Check if it is installed:
```
gh --version
```

If not installed, install it from:  
https://cli.github.com/

---

## Workflow Recommended

### 1. Find the PR Number

Open the PR on GitHub.

Example PR URL: `https://github.com/AY2526S2-CS2103T-W13-3/tp/pull/43`

The **PR number** is: `43`

---

### 2. Use the GitHub Code Button

On the PR page:

1. Click the **Code** dropdown.
2. Look for **GitHub CLI**.
3. Copy the command shown.

Example:
```
gh pr checkout 43
```

This will:

- fetch the PR branch
- create a **local branch**
- automatically **checkout** to that branch

You are now working on the **PR code locally**.

---

### 4. Test the Changes

You can now:

- run the program
- inspect the code
- test the feature

---

### 5. Return to Your Branch

After testing, switch back to your working branch.

Example:
```
git checkout master
```

---

## Optional: Delete the Local PR Branch

If you want to clean up afterwards:
```
git branch -d <pr-branch-name>
```

---

## Notes

- This does **not modify your fork**.
- It only creates a **temporary local branch** for testing.
- This is recommended before approving complex PRs.